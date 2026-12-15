| Usuario | Prueba | Resultado esperado |
| :--- | :--- | :--- |
| `rdiaz` | Abre `dsa.msc` y restablece la contraseña de `igil` | ![Restablecer contraseña igil](Img/Foto1.png) |
| `rdiaz` | Intenta restablecer la de `mlopez` | ![Acceso denegado mlopez](Img/Foto2.png) |
| `rdiaz` | Intenta crear un usuario en Secretaria | ![Acceso denegado crear usuario](Img/Foto3.png) |
| `mlopez` | Crea un archivo en `\\SRV-XXX-DC01\Materiales-XXX` | ![Crear archivo permitido](Img/Foto4.png) |
| `igil` | Abre ese archivo e intenta crear otro | ![Lectura permitida escritura denegada](Img/Foto5.png) |
| `pruiz` | Iniciar sesión | ![Inicio de sesión cuenta deshabilitada](Img/Foto6.png) |
