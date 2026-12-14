| Comprobación | Captura de evidencia |
| :--- | :--- |
| `Get-ADOrganizationalUnit -Filter * \| Select-Object Name, DistinguishedName` | ![Get-ADO](Img/Foto1.png) |
| `Get-ADUser -Filter * -SearchBase "OU=Profesorado,DC=xxx,DC=internal" -Properties Department, Title \| Select-Object Name, Department, Title, Enabled` | ![Nivel funcional](Img/Foto2.png) |
| `Get-ADGroupMember DL_Materiales_M` | ![Nivel funcional](Img/Foto3.png) |
