En este apartado se discutirán tres características de calidad que deberían ser implementadas en desarrollo como parte de los requisitos.

A continuación, nombraré características que son críticas y que deben ser adoptadas en las fases de requisitos y diseño, basándome en el sentido de nuestro proyecto y su uso futuro:
 
## Mantenibilidad
- **¿Por qué?:** MDX debe ser mantenible con el paso del tiempo. Su mantenimiento tiene que ser efectivo y eficiente, permitiendo realizar modificaciones como añadir nuevas funcionalidades, corregir errores o hacer ajustes sin afectar la experiencia del usuario.
 
- **Implementación:** Separar todo en módulos independientes que no se afecten entre sí. Además, utilizar un sistema de versionado en Git y organizar todo en ramas, para poder realizar cambios sin comprometer el sistema principal.  

- Todo quedaría como un requisito funcional descrito como:  
>**Un sistema basado en interfaces que manejen las dependencias entre los submódulos.**

![image](https://github.com/user-attachments/assets/69fb5fca-b706-4665-bd15-e93a160b0a04)
 
## Disponibilidad (subcaracterística de Fiabilidad)
- **¿Por qué?:** MDX tiene que estar siempre operativa, ya que gestionará datos muy importantes para empresas. No puede permanecer mucho tiempo fuera de servicio debido a actualizaciones o mantenimiento por errores.

- **Implementación:** Esto se puede lograr mediante una arquitectura cliente-servidor distribuida. De esta manera, si un elemento falla, el sistema puede seguir funcionando o al menos notificar del fallo.

- Incluiremos un requisito no funcional que se describa como:  
>**MDX debe tener una disponibilidad del 100% durante el horario laboral (8:00 a 20:00, por ejemplo), con un tiempo de inactividad máximo de 10 minutos al mes para mantenimiento programado.**

![image](https://github.com/user-attachments/assets/2d5371d1-8884-4c04-a01e-8ab6f4ebfdbd)


## Seguridad
- **¿Por qué?:** La aplicación MDX maneja información muy sensible que no puede ser accesible para todos los usuarios. Además, debe diferenciar entre los rangos de la empresa para determinar quién puede visualizar dicha información.

- **Implementación:** Se creará un sistema de acceso altamente restringido que diferencie entre los rangos de la empresa, ocultando información sensible a usuarios sin los permisos necesarios.
- El requisito no funcional seria descrito como: 

>**Un control de acceso basado en roles, permitiendo visualizar la información sensible solo a los usuarios con los permisos necesarios. Esto puede incluir un sistema de doble factor con aplicaciones como Authenticator, que envíe un código al móvil personal de cada usuario.*

![image](https://github.com/user-attachments/assets/1ff551be-1bb6-4168-8bfa-91846280c3b9)
<br>
* **03/12/2024:** Este día se han realizado modificaciones para mejora de la página, enfocadas en aspectos visuales y estéticos.
