| Usuario | Prueba | Resultado esperado |
| :--- | :--- | :--- |
| `rdiaz` | Abre `dsa.msc` y restablece la contraseña de `igil` | ![Restablecer contraseña igil](Img/1.png) |
| `rdiaz` | Intenta restablecer la de `mlopez` | ![Acceso denegado mlopez](Img/2.png) |
| `rdiaz` | Intenta crear un usuario en Secretaria | ![Acceso denegado crear usuario](Img/3.png) |
| `mlopez` | Crea un archivo en `\\SRV-XXX-DC01\Materiales-XXX` | ![Crear archivo permitido](Img/4.png) |
| `igil` | Abre ese archivo e intenta crear otro | ![Lectura permitida escritura denegada](Img/5.png) |
| `pruiz` | Iniciar sesión | ![Inicio de sesión cuenta deshabilitada](Img/6.png) |
```[cite: 4]
