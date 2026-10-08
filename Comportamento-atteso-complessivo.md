# Comportamento atteso complessivo
## Scopo operativo e perimetro reale della "sandbox"

Nel codice la parola "sandbox" indica una cosa precisa e limitata: un **elenco di processi** (identificati dal percorso dell'eseguibile al momento della creazione) le cui syscall vengono deviate verso un gestore del driver. Per questi processi, e solo per loro, il driver modifica il risultato di **tre** syscall:

| Syscall agganciata | Condizione che modifica il risultato | Valore restituito al processo | Riferimento |
|---|---|---|---|
| `NtOpenFile` | ultimo componente del percorso che inizia con `prot` (senza distinzione maiuscole/minuscole) | `STATUS_NO_SUCH_FILE` | [syscall_table.cpp — SyscallHookRoutineNtOpenFile](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L251-L257) |
| `NtCreateFile` | stessa condizione | `STATUS_NO_SUCH_FILE` | [syscall_table.cpp — SyscallHookRoutineNtCreateFile](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L259-L265) |
| `NtQuerySystemInformation` | classe `SystemFirmwareTableInformation` | `STATUS_NOT_SUPPORTED` (o `STATUS_INFO_LENGTH_MISMATCH` se il buffer è troppo piccolo) | [syscall_table.cpp — SyscallHookRoutineNtQuerySystemInformation](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L267-L322) |

Gli hook sono registrati soltanto in [syscall_table.cpp — SyscallTableInitialize](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L328-L357). Tutte le altre syscall dei processi sandboxati vengono inoltrate al gestore originale di Windows senza modifiche.

Ciò che la sandbox **non** fa:

- non isola memoria, rete, registro o altri processi;
- non blocca le syscall in generale: le intercetta tutte, ma ne modifica il risultato solo in tre casi;
- non nega l'accesso con `STATUS_ACCESS_DENIED`: per i file restituisce `STATUS_NO_SUCH_FILE`, cioè fa sembrare il file inesistente ([syscall_table.cpp — CheckAndHide](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L228-L249));
- non agisce sulle altre syscall che lavorano sui file, ad esempio l'elenco di una directory o la lettura degli attributi (vedi [Sand7](comportamento-atteso-sand7.md#casi-in-cui-il-blocco-non-si-applica)).

## Condizioni necessarie all'attivazione

Il comportamento descritto si attiva solo se valgono tutte le condizioni seguenti. Non è una guida al setup: elenca solo i vincoli che il codice impone.

1. **Sistema operativo**: versione principale 6 o 10 ([driver.cpp — DriverpIsSupportedOS](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/driver.cpp#L207-L224)). Altrimenti `DriverEntry` restituisce `STATUS_CANCELLED`.
2. **CPU con VMX disponibile e abilitato**, tipo di memoria write-back in `IA32_VMX_BASIC`, VMXON abilitato in `IA32_FEATURE_CONTROL`, e supporto EPT segnalato da `EptIsEptAvailable` ([vm.cpp — VmpIsVmxAvailable](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L185-L227)). Altrimenti `VmInitialization` restituisce `STATUS_HV_FEATURE_UNAVAILABLE`. Nota: l'EPT viene richiesto da questo controllo anche se poi non viene attivato nella VMCS (`enable_ept = false`, [vm.cpp — VmpSetupVmcs](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L673-L681)).
3. **Hypervisor non già installato**: se `CPUID` segnala già HyperPlatform, `VmInitialization` restituisce `STATUS_CANCELLED` ([vm.cpp — VmpIsHyperPlatformInstalled](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L1070-L1082)).
4. **Registrazione della notifica di creazione processi riuscita** ([process_tracer.cpp — ProcessTracerInitialize](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L128-L134)). `PsSetCreateProcessNotifyRoutineEx` richiede che il driver sia linkato con `/INTEGRITYCHECK`. Nel progetto questa opzione compare solo per la configurazione `Debug|x64` ([HyperPlatform.vcxproj](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/HyperPlatform.vcxproj#L67)). Una build Release probabilmente fallirebbe in questo punto.
5. **Eseguibile avviato dopo il caricamento del driver e con percorso presente nell'elenco** (vedi sotto).

## Flusso dall'avvio del driver all'esecuzione dei test

```text
sc start  →  DriverEntry (driver.cpp)
  ├─ LogInitialization(\SystemRoot\HyperPlatform.log, COM2)
  ├─ DriverpIsSupportedOS
  ├─ GlobalObject / Perf / Util / PowerCallback / HotplugCallback
  ├─ ProcessTracerInitialize      → registra ProcessCreationOrDeletionCallback
  ├─ SyscallTableInitialize       → mappa ntdll, ricava gli SSN, registra 3 hook
  ├─ SystemGatesInitialize        → salva IA32_LSTAR originale
  └─ VmInitialization             → per ogni CPU logica: VMXON, VMCS, VMLAUNCH
                                     (guest EFER.SCE = 0, #UD nell'exception bitmap)
        "The VMM has been installed."

Avvio di sandN.exe
  └─ ProcessCreationOrDeletionCallback
        percorso immagine con prefisso in g_sandboxed_processes_paths?
           sì → aggiunto alla lista (EPROCESS + PID)  "Added process to sandbox ..."

Qualsiasi processo esegue SYSCALL (CPL 3)
  └─ EFER.SCE = 0 → #UD → VM exit (ExceptionOrNmi)
       └─ VmmpHandleException → VmmpHandleUdDueToSyscallOrSysret
            ├─ emula SYSCALL (RIP = LSTAR, RCX, R11, RFLAGS, CS/SS)
            └─ processo corrente in lista?
                  no → riparte nel gestore originale di Windows
                  sì → RIP = AsmSyscallGateEntry
                         └─ SyscallGate → hook per SSN (RAX & 0xFFF)?
                               nessun hook / hook restituisce true → jmp al gestore originale
                               hook restituisce false → RAX = NTSTATUS scelto, SYSRET

Ritorno in user mode (SYSRET a CPL 0)
  └─ EFER.SCE = 0 → #UD → VM exit → EmulateSysret
```

L'ordine di inizializzazione è quello di [driver.cpp — DriverEntry](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/driver.cpp#L65-L186). Il tracer e la tabella degli hook sono pronti **prima** che venga attivata la virtualizzazione.

## Quattro momenti da non confondere

1. **Avvio del driver.** `DriverEntry` viene eseguito. Il caricamento può fallire prima della virtualizzazione: sistema non supportato, notifica non registrata, `ntdll` non mappabile.
2. **Attivazione dell'hypervisor.** Avviene in `VmInitialization` tramite `UtilForEachProcessor(VmpStartVm, ...)`, una volta per **ogni processore logico** ([vm.cpp — VmInitialization](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L143-L182)). Da quel momento il sistema già in esecuzione continua a girare come guest. Su ogni CPU, nella VMCS, il bit `SCE` di `EFER` del guest è azzerato ([vm.cpp — VmpSetupVmcs](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L729-L733)) e l'eccezione `#UD` provoca un VM exit ([vm.cpp — VmpSetupVmcs](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L695-L696)). Se l'attivazione fallisce su una CPU, `VmpStopVm` viene richiamato su tutte e il driver non si carica.
3. **Riconoscimento di un processo target.** Avviene solo alla **creazione** del processo, nella callback del tracer.
4. **Applicazione della policy.** Avviene a ogni syscall del processo target, ma produce un effetto solo nei tre casi della tabella iniziale.

## Identificazione dei processi target

[process_tracer.cpp — g_sandboxed_processes_paths](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L7-L17) contiene otto **percorsi completi** in formato NT, terminati da una stringa vuota:

```cpp
L"\\??\\C:\\Users\\WDKRemoteUser\\Desktop\\sand.exe",
L"\\??\\C:\\Users\\WDKRemoteUser\\Desktop\\sand1.exe",
...
L"\\??\\C:\\Users\\WDKRemoteUser\\Desktop\\sand7.exe",
L"" // This array MUST terminate with an empty entry
```

Il criterio, in [process_tracer.cpp — ProcessCreationOrDeletionCallback](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L112-L126), funziona così:

- `ShouldSkipProcess` esclude i processi senza `ImageFileName` e quelli il cui percorso non inizia con `\` ([righe 89–101](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L89-L101)). Il commento parla anche di un percorso WSL (`\Device\lxss`), ma il codice non lo gestisce: **divergenza commento/codice**.
- `IsPathSandboxed` usa `RtlPrefixUnicodeString(candidate, ImageFileName, TRUE)`: la voce dell'elenco deve essere **prefisso** del percorso immagine, con confronto **case-insensitive** ([righe 103–110](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L103-L110)). Poiché ogni voce termina con `.exe`, in pratica conta il percorso completo, non il solo nome. Uno `sand1.exe` copiato in un'altra cartella **non** viene riconosciuto. 

- Il processo riconosciuto viene inserito in una lista protetta da spinlock, come `SANDBOXED_EPROCESS_ENTRY { EPROCESS, PID }`. Viene preso un riferimento all'`EPROCESS` ([righe 60–84](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L60-L84)).
- Durante le syscall l'appartenenza si verifica **confrontando il puntatore `EPROCESS` corrente** (`PsGetCurrentProcess`), non il nome o il PID ([process_tracer.cpp — ProcessTracerIsProcessSandboxed](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L160-L179)).
- Quando il processo termina, la voce viene rimossa **per PID** ([righe 31–58](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L31-L58)).

Il README chiede di "modificare i path dei processi sandboxati" ([README.md](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/README.md)), in accordo con il codice. Gli appunti del progetto parlano invece di "nomi dei processi": il codice usa **percorsi completi**.

### Processi figli e processi preesistenti

- Non esiste una logica di ereditarietà. Il PID del processo padre non viene consultato: un figlio creato da `sand7.exe` è sandboxato solo se il **suo** percorso compare nell'elenco.
- La callback scatta solo alla creazione: un eseguibile già in esecuzione quando il driver viene caricato non viene mai inserito nella lista.

## Percorso concreto di intercettazione

Il meccanismo non usa hook su `IA32_LSTAR` né patch del kernel. Sfrutta un'eccezione provocata di proposito.

1.Con `EFER.SCE = 0` l'istruzione `SYSCALL` genera `#UD`. Il bit 6 dell'exception bitmap trasforma quel `#UD` in un VM exit ([vm.cpp — VmpSetupVmcs](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L774)). Gli appunti su `EFER.SCE` e `#UD` sono quindi **confermati**.
2.`VmmpHandleException` instrada il vettore `#UD` verso `VmmpHandleUdDueToSyscallOrSysret`. Se questa restituisce `false`, l'eccezione viene reiniettata nel guest ([vmm.cpp — VmmpHandleException](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vmm.cpp#L769-L773)).
3. [vmm.cpp — VmmpHandleUdDueToSyscallOrSysret](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vmm.cpp#L645-L665) prende tre strade:
   - IRQL del guest `>= DISPATCH_LEVEL`: restituisce `false`, quindi `#UD` reiniettato;
   - CPL del guest 0: il `#UD` viene trattato come `SYSRET` ed emulato (`EmulateSysret`);
   - CPL > 0: il `#UD` viene trattato come `SYSCALL` ed emulato (`EmulateDecodedSyscallFast`). Se il processo è sandboxato, `GuestRip` viene sostituito con `AsmSyscallGateEntry`.
4. La versione che decodificava l'istruzione con Zydis è **commentata** ([righe 667–733](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vmm.cpp#L667-L733)). Di conseguenza qualsiasi `#UD` nato in user mode a IRQL bassa viene trattato come `SYSCALL`, anche se proviene da un'altra istruzione non valida (es. `UD2`), e qualsiasi `#UD` in kernel mode viene trattato come `SYSRET`.
5. Gate e dispatcher: `AsmSyscallGateEntry` costruisce un frame e chiama `SyscallGate`, che cerca un hook con indice `RAX & 0xFFF` ([system_gates.cpp — SyscallGate](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/system_gates.cpp#L13-L25)).

### Intercettazione, osservazione e modifica del risultato

| Livello | Chi lo subisce | Effetto |
|---|---|---|
| Intercettazione (VM exit su `SYSCALL`) | **tutti** i processi in user mode, su tutte le CPU | nessun effetto funzionale previsto, solo costo prestazionale |
| Deviazione al gate | solo i processi presenti nella lista | la syscall passa da `SyscallGate` |
| Osservazione (log) | processi sandboxati, solo nei casi agganciati | messaggi di debug |
| Modifica del risultato | processi sandboxati, solo per i tre hook e le relative condizioni | `RAX` impostato dal driver; la syscall originale **non** viene eseguita |

Quando un hook restituisce `false`, `AsmSyscallGateEntry` ripristina i registri, con `RAX` già modificato, e torna in user mode con `SYSRET` senza chiamare il gestore di Windows ([x64.asm — AsmSyscallGateEntry](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/Arch/x64/x64.asm#L115-L165)). Gli altri parametri di output della syscall, come `FileHandle` e `IoStatusBlock`, non vengono scritti.

## Tabella delle condizioni

| Condizione | Comportamento atteso | Evidenza nel codice |
|---|---|---|
| OS con versione principale diversa da 6/10 | `DriverEntry` → `STATUS_CANCELLED` | [driver.cpp — DriverpIsSupportedOS](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/driver.cpp#L207-L224) |
| VMX assente/disabilitato o EPT non disponibile | `STATUS_HV_FEATURE_UNAVAILABLE`, driver non caricato | [vm.cpp — VmpIsVmxAvailable](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L185-L227) |
| `ntdll` non mappabile | `SyscallTableInitialize` fallisce, driver non caricato | [syscall_table.cpp — SyscallTableInitialize](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L337-L341) |
| Un hook non risolto per nome | il driver si carica comunque; log `Hooks status: 0` | [syscall_table.cpp — SyscallTableInitialize](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L347-L356) |
| Processo con percorso non in elenco | le syscall sono intercettate ma tornano al gestore originale | [vmm.cpp — VmmpHandleUdDueToSyscallOrSysret](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vmm.cpp#L656-L663) |
| Processo in elenco avviato dopo il driver | inserito nella lista, syscall deviate al gate | [process_tracer.cpp — ProcessCreationOrDeletionCallback](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/process_tracer.cpp#L112-L126) |
| Processo sandboxato, syscall senza hook | inoltrata a `OriginalSyscallHandlerAddress` | [system_gates.cpp — SyscallGate](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/system_gates.cpp#L18-L22) |
| Sandboxato, `NtOpenFile`/`NtCreateFile` su nome che inizia con `prot` | `STATUS_NO_SUCH_FILE`, log `... protected` | [syscall_table.cpp — CheckAndHide](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L237-L242) |
| Sandboxato, `OBJECT_ATTRIBUTES` illeggibili | `RAX` = codice dell'eccezione, syscall non inoltrata | [syscall_table.cpp — CheckAndHide](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L243-L246) |
| Sandboxato, `NtQuerySystemInformation(SystemFirmwareTableInformation)` | `STATUS_NOT_SUPPORTED` (o `STATUS_INFO_LENGTH_MISMATCH`) | [syscall_table.cpp — SyscallHookRoutineNtQuerySystemInformation](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/syscall_table.cpp#L272-L319) |
| `#UD` a IRQL ≥ `DISPATCH_LEVEL` | eccezione reiniettata nel guest | [vmm.cpp — VmmpHandleUdDueToSyscallOrSysret](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vmm.cpp#L650-L652) |

## Log realmente presenti

Il driver scrive nel file `\SystemRoot\HyperPlatform.log` e sulla porta seriale COM2 ([driver.cpp — DriverEntry](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/driver.cpp#L70-L83)). Nelle build Release il livello è `Info`: i messaggi `DEBUG`, che includono tutti quelli della sandbox, **non** vengono emessi. Se è definito `HYPERPLATFORM_LOG_DISABLE`, nessun log viene compilato ([log.h](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/log.h#L27-L101)).

| Messaggio (stringa di formato) | Livello | Quando |
|---|---|---|
| `Initializing VMX for the processor %lu.` / `Initialized successfully.` | INFO | per ogni CPU ([vm.cpp — VmpStartVm](https://github.com/DanyDollaro/HyperPoC/blob/67ff6826a3c4e865e399a28fe2dd7c26a9247ee0/HyperPlatform/vm.cpp#L356-L368)) |
| `The VMM has been installed.` | INFO | fine di `DriverEntry` |
| `Resolved %s %Xh` | DEBUG | per ogni syscall `Nt*` risolta da `ntdll` |
| `Hooks status: %x` | DEBUG | 1 se i tre hook sono stati registrati |
| `Added process to sandbox { eprocess: %llXh, id: %Xh } ` | DEBUG | processo target creato |
| `Removing process from sandbox due to termination ...` | DEBUG | processo target terminato |
| `NtOpenFile protected: "%wZ"` / `NtCreateFile protected: "%wZ"` | DEBUG | accesso nascosto a un file `prot*` |
| `NtQuerySystemInformation(SystemFirmwareTableInformation) provider='%s' ...` e `blocked firmware table query provider='%s'` | DEBUG | richiesta di tabelle firmware |
| `Uninstalling VMM.` / `The VMM has been uninstalled.` | INFO | scaricamento del driver |

## Comportamento normale e anomalie

- **Normale.** Il sistema resta utilizzabile dopo l'avvio del driver. I processi non in elenco funzionano come prima. Un processo `sandN.exe` avviato dalla cartella prevista produce `Added process to sandbox`, vede inesistenti i file il cui nome inizia con `prot` e riceve `STATUS_NOT_SUPPORTED` quando interroga le tabelle firmware.
- **Nessun log `Added process`.** Le cause compatibili con il codice sono: percorso diverso da quelli in elenco, processo avviato prima del driver, build senza log di debug.
- **Anomalie possibili :**
  - un `UD2` volontario in user mode non produce l'eccezione attesa, perché viene emulato come `SYSCALL`;
  - le syscall `win32k`, con SSN ≥ `0x1000`, vengono mascherate con `& 0xFFF` e potrebbero coincidere con l'indice di uno degli hook, per i processi sandboxati che usano la GUI;
  - il gate usa offset fissi su `GS` (`gs:[10h]`, `gs:[1A8h]`) e non gestisce cambi di `CR3`: su sistemi con KVA Shadow (KPTI) attivo il percorso potrebbe non essere valido;
  - all'arresto, il percorso di terminazione non ripristina `EFER.SCE` (vedi [Struttura interna](struttura-interna-progetto.md#rilascio-delle-risorse-e-arresto)).