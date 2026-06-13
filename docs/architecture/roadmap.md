# Full de Ruta de Desenvolupament (Roadmap)

## Objectiu
Aquest document defineix les "Tasques Atòmiques" de desenvolupament per a la creació de l'App de Gestió de Màquines Virtuals. L'aplicació serà una **Aplicació d'Escriptori en Python amb GUI** destinada exclusivament a l'equip TIC.

## Fase 1: Estructura de l'Aplicació d'Escriptori i Connexió Base
*   **Tasques Atòmiques:**
    1.  **Inicialització del Projecte GUI:** Configurar l'esquelet de l'aplicació d'escriptori utilitzant un framework gràfic de Python (ex. `tkinter`, `PyQt` o `CustomTkinter`).
    2.  **Mòdul de Connexió (vcsim & Producció):** Crear una classe central per gestionar la connexió via `pyVmomi`.
        *   Implementar la lectura automàtica de les credencials mitjançant el paquet `python-dotenv` des d'un fitxer local `.env`.
        *   El sistema s'haurà de connectar al vCenter 8.0 (pel port TCP 443 a la VLAN de gestió).
    3.  **Sistema de Verificació TLS:** Integrar un selector que permeti desactivar temporalment el context SSL (`ssl._create_unverified_context()`) només en entorns de desenvolupament amb `vcsim`, i forçar-ne l'ús en l'entorn de producció.

## Fase 2: Lògica de Nucli i Operacions d'Inventari
*   **Tasques Atòmiques:**
    1.  **Lectura d'Inventari de vSphere:** Desenvolupar el codi per iterar jeràrquicament sobre l'inventari i recollir dades de Màquines Virtuals (Nom, Estat, Datastore, etc.). L'aplicació s'ha de dissenyar tenint en compte que només tindrà accés *Read-Only* a l'arrel de l'inventari.
    2.  **Fils en Segon Pla (Background Threads):** Implementar l'execució d'aquestes trucades de xarxa asíncrones (obtenció d'inventari) mitjançant la llibreria `threading` o `asyncio` per tal d'evitar congelacions en la interfície gràfica de l'escriptori.
    3.  **Visualització a la GUI:** Connectar les dades recollides i mostrar-les en una taula interactiva o arbre de nodes dins de la interfície de l'usuari.

## Fase 3: Operacions d'Energia i Gestió de "Tasks" Asíncrones
*   **Tasques Atòmiques:**
    1.  **Mètodes d'Acció Power:** Implementar l'execució dels mètodes de `pyVmomi` associats als únics permissos de l'aplicació:
        *   `PowerOnVM_Task`
        *   `PowerOffVM_Task`
        *   `ResetVM_Task`
    2.  **Polling Bàsic per a Tasques de vSphere:** Crear un mòdul controlador encarregat d'esperar (*wait for task*) el resultat de qualsevol operació d'energia. Aquest procés ha de córrer en un fil secundari en segon pla que consulti (*polling*) el `vim.Task.info.state` per actualitzar de manera asíncrona l'estat a la GUI de l'usuari (sense usar sistemes complexos com Celery).

## Fase 4: Validació, Proves en Simulador i Desplegament
*   **Tasques Atòmiques:**
    1.  **Tests al Simulador `vcsim`:** Creació d'un script d'inici (mock) o proves unitàries sobre un contenidor/binari de `vcsim` per assegurar-se que la GUI interactua correctament abans de passar a producció.
    2.  **Empaquetament de l'Aplicació (Build):** Utilitzar eines com `PyInstaller` o `cx_Freeze` per construir un executable independent i autònom per al sistema operatiu utilitzat pel departament TIC, facilitant la distribució.
