En este apartado se discutirán tres características de calidad que deberían ser implementadas en desarrollo como parte de requisitos. 
 
A continuación, nombrare características que son críticas y que deben ser adoptadas en las fases de requisitos y diseño basándome en el sentido de nuestro proyecto y su uso futuro:  
## Mantenibilidad
- **¿Por qué?:** MDX debe ser mantenible con el paso del tiempo, y tiene que ser efectivo y eficiente su mantenimiento, y poder modificarse añadiendo nuevas funcionalidades, corrección de errores o ajustes sin afectar la experiencia al usuario. 
 
- **Implementación:** Separar todo en módulos diferentes y que no se afecten entre sí. Además del uso del versionado en Git y diferenciar todo en ramas para poder hacer cambios sin afectar al sistema principal.   

- Todo quedaria como un requisito funcional descrito como:  
>**Un sistema basado en interfaces que manejen las dependencias entre los submódulos.**
 
## Disponibilidad (subcaracterística de Fiabilidad)
- **¿Por qué?:** MDX tiene que estar siempre operativa debido que gestionara datos muy importantes para empresas y no puede pasar mucho tiempo actualizándose o en mantenimiento por errores.   

- **Implementación:** Esto se puede evitar con una arquitectura de cliente-servidor distribuida que si un elemento falla el sistema pueda seguir funcionando o que se avise del fallo.   

- Incluiremos un requisito no funcional que se describa como:  
>**MDX debe tener una disponibilidad del 100% durante el horario laboral 8:00 a 20:00 por ejemplo, con un tiempo de inactividad máximo de 10 minutos al mes para mantenimiento programado.**

## Seguridad
- **¿Por qué?:** La aplicación MDX maneja información muy sensible que no puede ser vista por todo el mundo, o se debe diferenciar entre rangos de la empresa que pueden ver esa información.  

- **Implementación:** Crear un sistema de acceso muy restringido que diferencie entre rangos de la empresa y que oculte información sensible a usuarios que no puedan verla.  
- El requisito no funcional seria descrito como: 

>**Un control de acceso basado en roles, permitiendo visualizar la información sensible solo a los usuarios con los permisos necesarios. Puede ser un sistema de doble factor con aplicaciones como autheticator que mande un código a el móvil personal de cada usuario.**