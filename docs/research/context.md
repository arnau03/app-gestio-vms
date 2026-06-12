# Context del Projecte: Gestió de Màquines Virtuals amb Python i vcsim

## 1. Introducció i Objectius
L'objectiu principal d'aquesta aplicació és proporcionar una eina de gestió i automatització de màquines virtuals (VM) en entorns VMware vSphere. L'aplicació s'escriu en **Python** i interactua directament amb l'API de vSphere per realitzar operacions comunes com:
*   Inventari de recursos (datacenters, hosts, datastores, xarxes i màquines virtuals).
*   Gestió del cicle de vida de les màquines virtuals (creació, eliminació, engegada, aturada i suspensió).
*   Configuració i modificació de paràmetres de hardware virtual (CPU, memòria, discs).
*   Obtenció de mètriques bàsiques de rendiment i estat de les VMs.

## 2. Arquitectura de l'Aplicació i Integració
Per interactuar amb els serveis de VMware de manera programàtica, l'arquitectura utilitza els següents components clau:

```mermaid
graph TD
    App[Aplicació Python] -->|API SOAP vSphere| SDK[pyVmomi]
    SDK -->|Connexió HTTPS / TLS| Simulator[vcsim (vCenter Simulator)]
    SDK -.->|Connexió Real (Producció)| vCenter[vCenter Server / ESXi Host]
```

### 2.1. pyVmomi (vSphere SDK per a Python)
`pyVmomi` és la llibreria SDK oficial de VMware per a Python que permet connectar-se i interactuar amb les APIs basades en SOAP de vSphere (vCenter Server i ESXi). 
*   **Objectes Gestionats (Managed Objects):** Tradueix els conceptes de vSphere (com `VirtualMachine`, `HostSystem`, `Datacenter`) en objectes de Python amb propietats i mètodes associats.
*   **Gestió de Connexions:** Administra sessions d'usuari (`SessionManager`), autenticació i el cicle de vida del client.

### 2.2. vcsim (vCenter Simulator)
`vcsim` és un simulador lleuger de vCenter Server i hosts ESXi desenvolupat en Go (dins del projecte `govmomi`). 
*   **Propòsit:** Permet provar l'aplicació localment sense requerir una llicència o una infraestructura real de VMware.
*   **Compatibilitat de l'API:** Implementa gran part dels mètodes estàndard de la vSphere Web Services API.
*   **Model d'inventari:** Crea un entorn simulat per defecte amb una estructura jeràrquica de Datacenter, Clúster, Host, Datastore i Màquina Virtual, la qual cosa facilita proves de cerca i modificació de l'inventari.

## 3. Beneficis del Disseny i de l'Entorn de Simulació
1.  **Desenvolupament Local Ràpid:** Evita la necessitat d'esperar per a l'accés o l'aprovisionament de laboratoris físics.
2.  **Seguretat en Proves Destructives:** Permet provar scripts de creació i eliminació massiva de màquines virtuals sense el risc d'afectar sistemes reals de producció.
3.  **Integració Contínua (CI/CD):** Es pot executar `vcsim` en contenidors efímers o processos de background per passar tests automàtics en pipelines de desplegament.
4.  **Cost Zero:** Reducció dels costos de llicenciament i hardware durant la fase de disseny i desenvolupament.
