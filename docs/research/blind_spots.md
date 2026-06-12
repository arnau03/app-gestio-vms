# Punts Cecs i Limitacions de l'Entorn de Simulació

Aquest document descriu els "punts cecs" (blind spots) i limitacions de l'ús de `vcsim` i `pyVmomi` que l'equip de desenvolupament ha de conèixer per evitar fallades o comportaments inesperats en moure el codi a producció.

## 1. Volatilitat i Falta de Persistència de l'Estat
*   **Comportament:** `vcsim` s'executa completament en memòria RAM.
*   **Risc:** Qualsevol operació de modificació de l'inventari (com ara la creació d'una nova VM, canvis en la configuració de xarxa o de CPU/RAM, apagats de hosts, etc.) es perdrà per complet quan es reiniciï el servei de `vcsim`.
*   **Acció mitigadora:** Els scripts de proves han de dissenyar-se per aixecar l'estat que necessiten des de zero (creant de manera programàtica els elements inicials) o bé utilitzar paràmetres de llançament estàndard de `vcsim` per a l'estructura inicial de l'inventari.

## 2. Cobertura Parcial de l'API de vSphere
Tot i que `vcsim` és excel·lent per a operacions bàsiques, no implementa la totalitat de la vSphere Web Services API.
*   **Mètodes no implementats:** Funcions de gestió avançada de clústers (com DRS, HA en detall), integració profunda amb NSX (xarxes definides per programari), control d'emmagatzematge vSAN, o gestió d'usuaris/permisos integrats amb un directori actiu (SSO).
*   **Èxits silenciosos (Silent Success / No-Op):** Alguns mètodes poden retornar un estat de finalitzat correctament en el simulador sense realitzar cap acció o validació interna, amagant potencials errors de sintaxi o paràmetres incorrectes que sí que fallarien en un entorn real.

## 3. Gestió de Certificats SSL/TLS i Seguretat
*   **El Problema:** El simulador genera un certificat SSL auto-signat temporal no reconegut pels magatzems de claus del sistema operatiu.
*   **La Solució Temporal:** En el codi Python es força l'ús d'un context SSL no verificat (`ssl._create_unverified_context()`).
*   **El Risc (Punt Cec de Seguretat):** Si aquest context no verificat es manté o es propaga de manera descuidada a l'entorn de producció, l'aplicació esdevindrà vulnerable a atacs de tipus *Man-in-the-Middle (MitM)*.
*   **Acció mitigadora:** S'ha d'implementar un sistema de configuració (com variables d'entorn) per activar o desactivar la verificació SSL depenent de l'entorn (Desenvolupament/Proves vs. Producció).

## 4. Diferències de Rendiment i Latència
*   **Comportament:** `vcsim` respon a les crides a l'API de manera pràcticament instantània (latència de mil·lisegons en local).
*   **Risc en Producció:** Un entorn real de vCenter amb centenars de hosts i milers de VMs té temps de resposta significativament més alts per a operacions de cerca i filtratge. A més, operacions asíncrones (com un *clone* de màquina virtual o la creació d'un snapshot) triguen minuts en lloc de segons.
*   **Acció mitigadora:** El codi de Python ha de fer un ús correcte de les **Tasques de vSphere (`vim.Task`)** per esperar de forma asíncrona la finalització d'operacions de llarga durada, en lloc d'assumir que tot s'executa instantàniament.
