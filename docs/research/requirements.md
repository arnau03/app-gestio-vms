# Requisits del Sistema i Paràmetres de Connexió

Aquest document detalla els requisits de programari, dependències, paràmetres de connexió i configuracions de `vcsim` necessàries per executar i provar correctament l'aplicació de gestió de màquines virtuals.

## 1. Requisits de l'Entorn de Python
L'aplicació està desenvolupada en Python. S'han de complir els següents requisits a l'entorn de desenvolupament o execució:

*   **Versió de Python:** Python 3.8 o superior (recomanat 3.11+; s'ha detectat Python 3.13.6 a l'entorn de treball).
*   **Dependència Principal:** `pyvmomi` (VMware vSphere SDK per a Python).
    *   Instal·lació bàsica: `pip install pyvmomi`
*   **Llibreries Standard Utilitzades:**
    *   `ssl`: Per configurar el context TLS i permetre connexions insegures al simulador.
    *   `urllib3` o `requests` (opcional): Si es requereixen crides HTTP auxiliars directes a les APIs REST de vSphere.

## 2. Requisits i Opcions de vcsim (vCenter Simulator)
Com que `vcsim` és un executable escrit en Go, no necessita instal·lació complexa, però requereix el següents paràmetres de llançament per ajustar l'inventari simulat:

### 2.1. Opcions de línia de comandes comuns per a `vcsim`
El comportament del simulador es pot modificar mitjançant arguments al terminal:

| Opció | Descripció | Valor per defecte | Exemple d'ús |
|---|---|---|---|
| `-httptest.serve` | Adreça i port IP on escoltarà el simulador. | `127.0.0.1:0` (port aleatori) | `-httptest.serve 127.0.0.1:8989` |
| `-dc` | Nombre de Datacenters a simular. | `1` | `-dc 2` |
| `-cluster` | Nombre de Clústers de computació per Datacenter. | `1` | `-cluster 2` |
| `-host` | Nombre de Hosts ESXi per Clúster. | `2` | `-host 4` |
| `-ds` | Nombre de Datastores a simular. | `2` | `-ds 3` |
| `-vm` | Nombre de Màquines Virtuals precreades per Clúster. | `2` | `-vm 10` |

### 2.2. Exemple de llançament recomanat per a desenvolupament
```bash
# Llança vcsim escoltant en el port 8989, creant 2 datacenters, 2 hosts i 5 VMs per defecte
vcsim -httptest.serve 127.0.0.1:8989 -dc 2 -host 2 -vm 5
```

## 3. Paràmetres de Connexió (pyVmomi a vcsim)
Per establir la connexió entre el nostre codi Python i el simulador `vcsim`, s'han d'especificar els següents paràmetres a la funció `SmartConnect` de `pyVim.connect`:

*   **Host:** `127.0.0.1` o `localhost` (o l'adreça on estigui corrent `vcsim`).
*   **Port:** El port especificat en el llançament (ex: `8989`).
*   **User:** Qualsevol cadena de text (ex: `admin` o `user`). `vcsim` no valida les credencials per defecte.
*   **Password:** Qualsevol cadena de text.
*   **SSL Context:** S'ha de passar un context SSL no verificat (`ssl._create_unverified_context()`). Com que el simulador genera un certificat TLS auto-signat temporal, les validacions HTTPS fallaran si no es desactiven explícitament.

### Fragment de codi de connexió segur per a proves:
```python
import ssl
from pyVim.connect import SmartConnect, Disconnect

# Desactivació de verificació de certificat SSL
ssl_context = ssl._create_unverified_context()

try:
    si = SmartConnect(
        host="127.0.0.1",
        port=8989,
        user="test_user",
        pwd="test_password",
        sslContext=ssl_context
    )
    print("Connexió establerta amb èxit al vcsim.")
    # ... operacions sobre l'inventari ...
finally:
    if 'si' in locals():
        Disconnect(si)
```
