# SOP: Generació de Credencials vSphere i Configuració Local

Aquest procediment operatiu estàndard detalla pas a pas les accions que l'equip TIC ha de realitzar directament a la interfície de vCenter 8.0 per proporcionar l'accés segur a l'App d'Escriptori de Gestió de VMs.

## 1. Creació del Rol Específic de Seguretat a vCenter 8.0
Es requereix l'aplicació del Principi de Mínim Privilegi per al Service Account que usarà l'aplicació.

1.  Accedir al client vSphere Web (vCenter 8.0) utilitzant un compte d'Administrador.
2.  Al menú principal, anar a **Administration** (Administració) > **Access Control** (Control d'Accés) > **Roles** (Rols).
3.  Fer clic a l'opció **NEW** per crear un nou rol.
4.  Anomenar el rol: `AppGestioVMs_Rol`.
5.  Navegar per la llista de permisos, i **només** activar les següents caselles:
    *   **Virtual machine** > **Interact** > **Power On** (`VirtualMachine.Interact.PowerOn`).
    *   **Virtual machine** > **Interact** > **Power Off** (`VirtualMachine.Interact.PowerOff`).
    *   **Virtual machine** > **Interact** > **Reset** (`VirtualMachine.Interact.Reset`).
    *   *(Nota: Els permisos de lectura de l'inventari s'apliquen automàticament de forma global per als usuaris vàlids del sistema, generalment com a part del rol 'Read-only' base).*
6.  Desar el rol.

## 2. Creació del Service Account (Usuari de Servei)
1.  Anar a **Administration** > **Single Sign-On** > **Users and Groups**.
2.  Seleccionar el domini corresponent (ex. `vsphere.local`).
3.  Fer clic a **ADD USER** (Afegir Usuari).
4.  Introduir el nom d'usuari (ex. `svc_app_vm_gestio`).
5.  Definir una contrasenya complexa i forta. Guardar temporalment aquesta contrasenya al porta-retalls o en un lloc segur d'un sol ús (mai persistir-la en documents públics).
6.  Desar l'usuari.

## 3. Assignació dels Permisos a l'Inventari
1.  Navegar a l'inventari principal (Vista **Hosts and Clusters** o l'arrel principal del vCenter).
2.  Fer clic a la pestanya **Permissions** (Permisos).
3.  Fer clic a **ADD** (Afegir Permís).
4.  Seleccionar el domini (ex. `vsphere.local`) i buscar l'usuari de servei creat prèviament: `svc_app_vm_gestio`.
5.  A la casella de Rol, assignar el rol creat: `AppGestioVMs_Rol`.
6.  Marcar la casella **Propagate to children** (Propagar als fills) per assegurar que els permisos es transfereixen a tot l'inventari (Datacenters, Clústers, i VMs inferiors).
7.  Acceptar per aplicar els canvis.

## 4. Configuració a l'Equip Local TIC (.env)
Com que l'aplicació d'escriptori corre directament des de la VLAN de gestió sense intermediaris ni Vault, les credencials residiran en format de variable d'entorn al mateix ordinador on s'executi.

1.  Obrir l'explorador d'arxius de l'ordinador local de l'equip TIC (on residirà l'executable de l'aplicació).
2.  Al directori arrel on es troba l'executable, crear un fitxer anomenat precisament `.env`.
3.  Obrir el fitxer amb el Bloc de Notes (o qualsevol altre editor de text de confiança) i incloure la informació del servidor vCenter 8.0 sense incloure cap proxy:

    ```env
    VCENTER_HOST=vcenter.vostradominidigital.local
    VCENTER_PORT=443
    VCENTER_USER=svc_app_vm_gestio@vsphere.local
    VCENTER_PASSWORD=LaContrasenyaExtretaDelPas2
    ```

4.  Desar l'arxiu de text.
5.  **Molt Important (Control d'Accés de l'SO):** Aplicar els permisos d'usuari de sistema operatiu a la màquina local sobre aquest fitxer (per exemple, mitjançant les propietats de seguretat de Windows) de tal manera que només l'usuari local TIC específic que utilitza l'aplicació en tingui permisos de lectura (`Read`).
