## Setup del progetto

### Prerequisiti:

Prima di iniziare è necessario verificare che il sistema supporti la virtualizzazione hardware richiesta dal progetto. HyperPlatform e' basato sul set di istruzioni VMX, specifico per processori intel, di conseguenza non funzionera' su processori AMD, i quali invece richiedono il set di istruzioni SVM (specifico di AMD).

Riguardo al software necessario per compilare il progetto e' neserraio Visual Studio 2022 o 2026 con WDK (Windows Driver Kit), una volta installati tutti i componenti si potra' aprire il progetto e compilarlo normalmente

### **Software necessario**

* Windows x64.  
* Visual Studio con workload C/C++.  
* Windows Driver Kit (WDK).  
* Git, per scaricare la repository.

### Abilitare il test signing

Poiché il progetto produce un driver kernel-mode, su un sistema Windows è necessario abilitare il **test signing** per caricare il file `.sys`. Questo permette a Windows di accettare driver firmati con la firma di test.

Apri un prompt dei comandi o PowerShell **come amministratore** ed esegui:

bcdedit /set testsigning on

Riavvia il computer per rendere effettiva la modifica.

### Clonare la repository

Il passo successivo consiste nel clonare la repository del progetto. La repository HyperPoC riporta come istruzioni minime proprio il clone del progetto, la modifica dei processi sandboxati e la compilazione del driver.

git clone https\://github.com/DanyDollaro/HyperPoC.git

Dopo il clone, entra nella cartella del progetto e apri la soluzione di Visual Studio presente nella repository.

### Configurare i processi sandboxati

Prima della compilazione è necessario modificare l’elenco dei processi che il progetto deve trattare come sandboxati. Questa configurazione si trova in `./HyperPlatform/process_tracer.cpp`, dove è presente un array di path di eseguibili controllati dal process tracer.

Negli esempi del progetto i percorsi fanno riferimento a file come `sand.exe`, `sand1.exe`, `sand2.exe` fino a `sand7.exe`, tutti espressi come path completi nel formato NT. 

Per esempio:

PCWSTR g\_sandboxed\_processes\_paths\[\] \= {  
  L"\\\\??\\\\C:\\\\Percorso\\\\Al\\\\Tuo\\\\sand1.exe",  
  L"\\\\??\\\\C:\\\\Percorso\\\\Al\\\\Tuo\\\\sand7.exe",  
  L""  
};

### **Nota importante**

* L’array deve terminare con una stringa vuota finale.  
* Se il percorso non corrisponde realmente all’eseguibile avviato, il processo non verrà riconosciuto come sandboxato.  
* Questa configurazione è fondamentale, perché il progetto applica la propria logica solo ai processi individuati dal tracer.

## **Compilare il progetto**

Il progetto deve essere compilato in **Visual Studio** con il supporto del **WDK**, perché il target è un driver Windows kernel-mode. Se Visual Studio non trova il toolset corretto o non riconosce il tipo di progetto driver, molto probabilmente il WDK non è installato oppure non è integrato correttamente.

### **Procedura di build**

1. Apri la soluzione del progetto in Visual Studio.  
2. Verifica che l’ambiente disponga del toolset driver del WDK.  
3. Seleziona la configurazione corretta, normalmente `x64`.

La documentazione tecnica collegata a HyperPlatform indica che il progetto è configurato come **Windows kernel-mode driver**, con target Windows desktop e build tramite toolchain WDK. Al termine della compilazione dovresti ottenere il file `.sys`, che rappresenta il driver da caricare nel sistema.

## **Creare il servizio del driver con sc.exe**

Una volta ottenuto il file `.sys`, bisogna registrarlo come servizio driver di Windows. Per farlo si usa `sc.exe`, lo strumento di controllo dei servizi di sistema.

Apri un prompt dei comandi come amministratore e usa un comando di questo tipo:

sc create HyperPlatform type= kernel binPath= "C:\\Percorso\\HyperPlatform.sys"

### **Significato dei parametri**

* `HyperPlatform`: nome del servizio.  
* `type=kernel`: indica che si tratta di un driver kernel-mode.  
* `binPath=`: percorso assoluto del file `.sys`.

Se vuoi rimuovere il servizio in seguito:

sc delete HyperPlatform

## **Avviare il driver**

Dopo aver creato il servizio, il driver può essere avviato sempre tramite `sc.exe`.

sc start HyperPlatform

Se l’avvio ha successo allora il sistema sara’ stato virtualizzato e le policy della sandbox saranno’ gia’ entrati in funzione.

## **Avviare il programma di test**

Dopo il caricamento del driver, puoi avviare il programma di test che hai configurato in `process_tracer.cpp`.

* **Sand1**, sample molto particolare: e’ un file di test che abbiamo fatto su misura, e’ un programma che scrive sulla console “Hello virtual machine” e lo abbiamo protetto con VMProtect, per dimostrare di riuscire a bypassare i suoi controlli per le VM, ma attualmente richiede una configurazione di sistema particolare che le menzioneremo in sede di esame.  
* **Sand7**, usato come test dimostrativo della logica di blocco sui file con prefisso `prot`, ma con limitazioni in macchina virtuale.

Dal punto di vista operativo, devi quindi:

1. assicurarti che l’eseguibile di test sia presente nel percorso configurato;  
2. verificare che il driver sia già stato avviato;  
3. eseguire il programma di test;  
4. osservare il comportamento atteso.

Nel caso dei test relativi ai file protetti, l’effetto atteso è che l’hypervisor intercetti la syscall e impedisca l’operazione prevista dalla policy.

## **Sequenza riassuntiva**

Per chiarezza, la procedura completa può essere riassunta così:

1. Abilitare il test signing su Windows.  
2. Clonare la repository del progetto.  
3. Modificare i path dei processi sandboxati in `HyperPlatform/process_tracer.cpp`.  
4. Compilare il progetto in Visual Studio con WDK.  
5. Individuare il file `.sys` generato dalla build.  
6. Creare il servizio driver con `sc create`.  
7. Avviare il driver con `sc start`.  
8. Eseguire il programma di test configurato.

## **Verifiche iniziali consigliate**

Prima di passare ai test veri e propri è utile controllare alcuni punti:

* La CPU supporta Intel VT-x / VMX.  
* La virtualizzazione è abilitata nel BIOS/UEFI.  
* Il WDK è installato correttamente e Visual Studio compila driver kernel-mode.  
* I path in `process_tracer.cpp` corrispondono davvero agli eseguibili usati.  
* Il file `.sys` è quello appena compilato.