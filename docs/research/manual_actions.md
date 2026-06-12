# Accions Manuals i Intervenció Humana Requerida

Aquest document recull totes aquelles tasques i configuracions que no es poden automatitzar des del codi de l'aplicació i que requereixen d'intervenció manual per part de l'administrador o desenvolupador.

## 1. Descàrrega i Configuració de `vcsim` (vCenter Simulator)
Atès que en l'entorn de desenvolupament local no es disposa de Docker o el compilador de Go, cal realitzar la instal·lació de `vcsim` de forma manual seguint aquests passos:

1.  **Descarregar el binari precompilat:**
    *   Accedir a la pàgina de publicacions oficial de `govmomi` a GitHub: [govmomi Releases](https://github.com/vmware/govmomi/releases).
    *   Descarregar el paquet corresponent al sistema operatiu i arquitectura (per a Windows de 64 bits, descarregar `govmomi_Windows_x86_64.zip`).
2.  **Extreure el fitxer executable:**
    *   Descomprimir el fitxer ZIP descarregat. A l'interior hi haurà l'executable `vcsim.exe` (i també `govc`).
3.  **Afegir al PATH o ubicar en el directori:**
    *   *Opció recomanada:* Moure l'arxiu `vcsim.exe` a una carpeta dedicada a executables (ex: `C:\tools\`) i afegir aquesta ruta a la variable d'entorn `PATH` del sistema operatiu.
    *   *Opció directa:* Col·locar l'arxiu `vcsim.exe` directament a l'arrel de l'espai de treball o directori del projecte per executar-lo mitjançant `./vcsim`.

## 2. Inicialització de l'Entorn Virtual de Python i Dependències
Abans de poder executar qualsevol script de Python que importi `pyVmomi`, s'ha de configurar manualment l'entorn virtual:

1.  **Creació de l'entorn virtual (`venv`):**
    ```powershell
    python -m venv .venv
    ```
2.  **Activació de l'entorn virtual (Windows PowerShell):**
    ```powershell
    .venv\Scripts\Activate.ps1
    ```
    *Nota: Si es rep un error de polítiques d'execució de scripts a Windows, es pot executar primer `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process` a la sessió actual.*
3.  **Instal·lació de llibreries requerides:**
    ```powershell
    pip install pyvmomi
    ```

## 3. Transició a un Entorn vCenter Real (Producció)
Quan l'aplicació s'hagi de desplegar en un entorn real connectat a servidors VMware vCenter físics, caldrà realitzar manualment les següents accions crítiques de seguretat i xarxa:

1.  **Creació de Comptes de Servei (Service Accounts):**
    *   Sol·licitar a l'administrador de VMware de l'organització la creació d'un usuari dedicat de vCenter (ex: `svc-vm-mgr@vsphere.local`).
    *   Assignar un **Rol personalitzat** a vCenter amb el principi de mínim privilegi (evitar el rol d'Administrador Global si només es necessita inventariar o encendre màquines virtuals).
2.  **Generació del fitxer de variables d'entorn (`.env`):**
    *   Crear un fitxer anomenat `.env` a l'arrel de l'aplicació per allotjar les credencials del servidor de manera segura.
    *   *Exemple de contingut del fitxer `.env`:*
        ```env
        VCENTER_HOST=vcenter.empresa.local
        VCENTER_PORT=443
        VCENTER_USER=svc-vm-mgr@vsphere.local
        VCENTER_PASSWORD=ElTeuPasswordSecretAqui
        VCENTER_VERIFY_SSL=true
        ```
    *   **MOLT IMPORTANT:** Cal verificar i assegurar-se que el fitxer `.env` està inclòs a `.gitignore` per evitar pujar de forma accidental claus o contrasenyes reals al repositori de Git.
3.  **Instal·lació de Certificats TLS de vCenter:**
    *   Descarregar els certificats de la CA arrel de vCenter (mitjançant l'adreça URL `https://<vcenter-ip>/certs/download.zip`).
    *   Instal·lar-los al magatzem de certificats de confiança del sistema on s'executi l'aplicació Python, de manera que la validació SSL/TLS sigui robusta i no es requereixi desactivar-la.
