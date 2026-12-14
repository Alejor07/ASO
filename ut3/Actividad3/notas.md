| Usuario | Prueba | Resultado esperado |
| :--- | :--- | :--- |
| `rdiaz` | Abre `dsa.msc` y restablece la contraseña de `igil` | Se permite |
| `rdiaz` | Intenta restablecer la de `mlopez` | Acceso denegado |
| `rdiaz` | Intenta crear un usuario en Secretaria | Acceso denegado: solo tiene delegado el cambio de contraseña |
| `mlopez` | Crea un archivo en `\\SRV-XXX-DC01\Materiales-XXX` | Se permite |
| `igil` | Abre ese archivo e intenta crear otro | Lee, pero no puede crear |
| `pruiz` | Iniciar sesión | No puede: la cuenta está deshabilitada |
```[cite: 4]
