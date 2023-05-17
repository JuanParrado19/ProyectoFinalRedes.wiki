# 1. Escrito sobre SDN

¿Qué es SDN?

La definición de SDN (Software-Defined Networking) se basa en la separación de la capa de control y la capa de datos en una red. En lugar de tener una arquitectura de red tradicional donde el hardware controla todas las funciones de la red, SDN utiliza un software centralizado para controlar el tráfico de la red. Esta separación permite una gestión más eficiente y programática del tráfico, así como una mayor flexibilidad en la implementación de políticas de seguridad y gestión de red. [1]

SDN se basa en una arquitectura de red compuesta por tres capas: la capa de aplicación, la capa de control y la capa de datos [2]. La capa de aplicación proporciona servicios y aplicaciones de red a los usuarios finales, mientras que la capa de control es la capa centralizada que administra la red, establece políticas de seguridad y gestiona el tráfico de la red. Por último, la capa de datos transporta el tráfico de la red.

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/63116950/6c1a1b25-66d4-42da-bda6-c00facc38f09)

Fig 1. Arquitectura base de SDN

¿Por qué es importante SDN?

SDN es importante porque proporciona una solución para la gestión de tráfico en las redes modernas. Con la creciente cantidad de dispositivos y aplicaciones que consumen ancho de banda, la gestión del tráfico se vuelve cada vez más compleja y difícil de administrar. SDN permite una gestión centralizada y programática del tráfico, lo que facilita la implementación de políticas de seguridad y la gestión de la red [3]. Además, SDN ofrece una mayor flexibilidad en la implementación de nuevas aplicaciones y servicios de red.

La arquitectura de red SDN también permite una mayor eficiencia en la gestión del tráfico de red. Al separar la capa de control y la capa de datos, SDN permite que la gestión del tráfico se centralice en un solo punto de control, lo que mejora la eficiencia y la escalabilidad de la red.

¿Cómo funciona SDN?

En una red SDN, los dispositivos de red se denominan "reenviadores" o "conmutadores", y su función principal es llevar el tráfico de la red de un punto a otro. El controlador de la red es una aplicación de software centralizada que se comunica con los conmutadores para definir el camino que debe seguir el tráfico de la red. El controlador también es responsable de implementar políticas de seguridad y gestionar el tráfico de red. Los conmutadores de la red llevan el tráfico de la red de un punto a otro siguiendo las reglas establecidas por el controlador [4].

El protocolo Open Flow es uno de los más utilizados en las redes SDN. Open Flow permite que el controlador de la red configure y administre los conmutadores de la red mediante la comunicación con el conmutador a través de una interfaz abierta [5]. De esta manera, el controlador puede enviar instrucciones al conmutador para configurar sus tablas de flujo y controlar el flujo de tráfico de la red.

En resumen, SDN es un enfoque de red que separa la capa de control y la capa de datos en una red, lo que facilita la gestión centralizada y programática del tráfico. SDN es importante porque proporciona una solución

¿Qué tipos existen?
Hay varios tipos de SDN, incluyendo SDN basado en Open Flow, SDN basado en API ´s, SDN basado en red virtualizada y SDN basado en redes definidas por software empresarial.
 
SDN basado en Open Flow: Este es el tipo de SDN más común y se basa en el protocolo Open Flow. En este enfoque, los dispositivos de red envían paquetes a un controlador de red centralizado que se encarga de tomar decisiones de enrutamiento y configuración de red [6]. El controlador de red programable puede comunicarse con los dispositivos de red mediante el protocolo Open Flow y usar una interfaz de programación de aplicaciones (API) para configurar la red.

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/63116950/9896aa58-fb47-4479-a2c0-135805e130fb)
Fig 2. Redes SDN con diferentes componentes de red y aplicaciones [7]

SDN basado en API ‘s: Este enfoque utiliza API ‘s para permitir la programación y la automatización de la red. En este caso, el controlador de red puede comunicarse con los dispositivos de red mediante API ‘s para programar y gestionar la red. Este enfoque puede ser útil para aquellos que no quieren utilizar el protocolo Open Flow [8].
 
SDN basado en redes virtualizadas: En este enfoque, se utilizan técnicas de virtualización de red para crear múltiples redes virtuales en una sola infraestructura física. Cada red virtual se gestiona de forma independiente y se pueden programar y configurar de forma separada. Esto permite una mayor flexibilidad y escalabilidad en la gestión de la red [9].
 
SDN basado en redes definidas por software empresarial: Este enfoque utiliza el software de red definido por el usuario para crear una red personalizada para una empresa o organización. La red se puede programar y configurar de forma centralizada, lo que permite una mayor eficiencia en la gestión de la red.
 
 
¿Cuáles son las ventajas y limitaciones comparado al paradigma tradicional de redes?
Las ventajas de SDN en comparación con el paradigma tradicional de redes incluyen:
 
-Mayor flexibilidad y escalabilidad: SDN permite a las organizaciones desplegar aplicaciones, servicios e infraestructuras rápidamente para alcanzar los objetivos propuestos por empresas en el menor tiempo posible.

-Mayor eficiencia en la gestión de la red.

-Automatización de la red.

-Reducción de los costos de gestión de la red: mediante la posibilidad de reutilizar el hardware existente, SDN limita la necesidad de invertir en hardware nuevo.

-Posibilidad de crear servicios personalizados para los usuarios: permite crear nuevos tipos de aplicaciones y modelos de negocio por parte de las empresas, que las beneficia y aumenta el valor de sus redes

Entre las limitaciones de SDN se encuentran:
 
-Dependencia de un controlador de red centralizado.

-Vulnerabilidades de seguridad en el controlador.

-Dificultades en la configuración del controlador: para implementar una política que abarque a la red completamente, los administradores de red, deben configurar un alto número de mecanismos y aparatos. Por ejemplo, todas las veces que una nueva máquina virtual se introduce en la red

-Posibles problemas de rendimiento en redes de gran escala: a la vez que las demandas de centros de datos aumentan rápidamente, la red debe crecer de la misma forma. Sin embargo, la red se vuelve más compleja con la suma de más aparatos de red que deben ser configurados y gestionados.

Referencias:

1.	Kantor, M., Biernacka, E., Boryło, P., Domżał, J., Jurkiewicz, P., Stypiński, M., & Wójcik, R. (2019). A survey on multi-layer IP and optical software-defned networks. Computer Networks, 162, 106844. https://doi.org/10.1016/J.COMNET.2019.06.022.

2.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1510. https://doi.org/10.1007/s11277-021-08100-3

3.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1512. https://doi.org/10.1007/s11277-021-08100-3

4.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1513. https://doi.org/10.1007/s11277-021-08100-3

5.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1519. https://doi.org/10.1007/s11277-021-08100-3

6.	Tran, B., Elamin, M., Tran, N. et al. Performance Analysis of Software Defined Network Concepts in Networked Embedded Systems. Mobile Netw Appl 25, 2051 (2020). https://doi-org.ez.unisabana.edu.co/10.1007/s11036-020-01541-3

7.	Tran, B., Elamin, M., Tran, N. et al. Performance Analysis of Software Defined Network Concepts in Networked Embedded Systems. Mobile Netw Appl 25, 2052 (2020). https://doi-org.ez.unisabana.edu.co/10.1007/s11036-020-01541-3

8.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1512. https://doi.org/10.1007/s11277-021-08100-3

9.	Hodaei, A. H., [Amin Hodaei], & Babaie, S. B., [Shahram Babaie]. (2021). A Survey on Trafc Management in Software‑Defned Networks: Challenges, Efective Approaches, and Potential Measures. Springer Nature, 1(1), 1511. https://doi.org/10.1007/s11277-021-08100-3

10.	Alcívar, P., & Navia, M. (2020). Comparativa entre red tradicional y red definida por software: Caso de estudio ESPAM MFL / Comparison. ResearchGate.https://www.researchgate.net/publication/341622961_Comparativa_entre_red_tradicional_y_red_definida_por_software_Caso_de_estudio_ESPAM_MFL_Comparison_between_traditional_network_and_software_defined_network_Case_of_study_ESPAM_MFL

11.	Barrera Pérez, M. Á. & Serrato Losada, N. Y. (2018). Estado del arte en redes definidas por software (SDN). Recuperado de: http://hdl.handle.net/11349/15613.


# 2. Metodología, planteamiento, montaje, configuración y funcionamiento de la red en Mininet
## Metodología

Primeramente, para empezar la metodología, es necesario descargar varios aplicativos, que nos permitirán desarrollar de manera correcta el proyecto estos son los siguientes: 

-Visual Studio code

-Oracle Virtual box

-Vagrant

-Putty

Y claramente Mininet, pero este se descarga ya estando dentro de la maquina virtual. Además de tener instalado python en el computador que será host de la maquina virtual.

Para instalar la maquina virtual, primeramente se necesita una ubicación con permisos públicos, como puede ser por ejemplo el escritorio, ahí se guardara tanto la maquina virtual y el Vagrant, y el Putty, de igual manera ahí se localizaran los repositorios clonados de Git (Ya sea de la universidad de Washington o de otro repositorio), esto para que la maquina virtual tenga un acceso mas fácil a los componentes que requiere, y no necesite de pedir permisos de administrador cada vez que requiere un recurso.

Después de finalizada la descarga de la maquina virtual, deberá dentro de la terminal de comandos de esta, escribir cientos comandos como lo son "Vagrant up", para configurar los demás servicios requeridos para el funcionamiento de la emulación de redes dentro de Mininet.

Para la configuración del uso de Visual studio, se requiere descargar una extensión que nos permitirá tener un control remoto de los componentes programables de Mininet, el nombre de la extensión es remote ssh, al abrir esta extensión se deberá escribir lo que el agente de Vangrant nos responda cuando por medio de la terminal, en la altura de carpetas donde se encuentra alojada se escriba el comando para recibir su configuración, luego de eso, ya se podrá conectar con el host de la maquina virtual.

Después de terminar estas configuraciones, ya se puede empezar a programar los componentes necesarios para la emulación de la red empresarial en archivos de python dentro de Visual studio, y luego ejecutara el archivo desde Mininet dentro de la maquina virtual para poder emular la red empresarial, y posteriormente realizar pruebas de conexión, estas pruebas se realizan desde la consola de vagrant.

Ahora explicada la metodología usada para poder realizar el proyecto, se puede explicar el planteamiento de la red empresaria que se llevara acabo.

## Planteamiento

Como planteamiento de red, se tiene como base el proyecto 2 de la universidad de Washintong, el cual se puede encontrar en el siguiente link: https://courses.cs.washington.edu/courses/csep561/22sp/projects/project2/. 

La topología consta de una red empresarial de 4 vlans, ubicadas en 3 "pisos" distintos del edificio de la empresa a la cual pertenecera la red, ademas de4 switches, y un controlador de red, y finalmente un host no confiable, el cual intentara entrar a la red y posiblemente vulnerarla.

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/63116950/d2794e67-4581-4bc1-bdb3-d040e6824010)


Como principal reto se tiene en bloquear el trafico de el host no confiable hacia el servidor, pero el resto de host si podria seguir comunicándose con el host no confiable, pero que el host no confiable no pueda descubrir las direcciones ip de las red privada de la empresa, esto quiere decir basicamente que se deben configurar ciertos Acl´s para que este trafico indeseado no afecte a la red empresarial. Esto se lograra creando un controlador Pox que cumpla con las condiciones que se requieren en la red empresarial.


## Montaje

Como montaje se tiene de referencia primeramente el archivo proporcionado por la universidad de Washintong y también la imagen mostrara en el punto anterior. 

Sin embargo se explicara la forma de la creación de los dispositivos de red en el archivo de python, como ejemplo se mostrara la configuración de las IPS de cada host y servidor de la red empresarial:

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/63116950/1786244d-c481-40e7-a23b-8e7f8a4f933f)

Y las subnets que se debe crear:

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/63116950/992e615b-3e0b-4b27-9a5b-7444a5e84751)

Y el resto del montaje de la red es básicamente suministrado por el archivo que se nos da de la universidad de Washintong. Como lo pueden ser los ID de los switches, de los routers o hasta de los hosts.


## Configuración
Primero clonamos el repositorio de mininet que contiene todos los archivos necesarios para poder trabajar en la maquina virtual. Despues de tener la VM (Virtual Machine) corriendo, configuramos SSH dentro de Visual Studio, el cual nos permite trabajar archivos dentro de la VM. 
Para poder configurar el SSH se necesita instalar un plugin de Visual Studio el cual nos permita trabajar SSH remoto. Con esto podremos configurar ssh a través del terminal la configuración se muestra con el comando Vagrant ssh-config. 

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/ab1d9ce8-d973-4023-b67a-34c1cc52587d)

Ya configurado el SSH, empezamos a trabajar dentro de los archivos de la maquina virtual. En donde para poder configurar la red empresarial, tenemos que modificar el controlador. 
 
![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/c596b6c0-1128-470f-83c9-8612a562f597)

Para poder modificar este controlador, es necesario tener Python instalado dentro de la maquina virtual. Además de POX mismo. Esto se logra a través del comando pip install pox. Python normalmente ya está instalado despues de haber clonado el repositorio y realizar el Vagrant up dentro de la carpeta de este. 
Para la configuración de la maquina virtual. Se descargo Virtual Box, y desde ahí se ejecuta el Linux Ubuntu. 
 
![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/8cf85ec6-8978-4112-87d5-27b0b931190d)

Despues de tener la maquina corriendo. Es necesario crear varias instancias de esta maquina para poder correr el controlador POX junto a la topología de red empresarial. Por lo que utilizamos PuTTY Para poder levantar estas instancias. 

La configuración de PuTTY se hace a través del SSH. En donde copiamos todos los datos de configuración dentro de PuTTY, creamos una llave de acceso privado para que acceder entrar a la maquina virtual y crear instancias de esta. 

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/7c481ab0-a479-47bd-a5c9-42684c118dcf)
![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/260f939d-3fb7-4cef-b7e2-725b2f0c7df3)


Para poder generar esta Key, se utilizo el mismo aplicativo de Putty, el cual a través de una ruta nos crea la key privada.

![image](https://github.com/JuanParrado19/ProyectoFinalRedes/assets/99045699/cc5b595a-466d-428c-a1e7-d4375c90486d)

  
 

## Funcionamiento

Para el funcionamiento de la red empresarial nos basamos en la red planteada por la red de Washington, para esto necesitamos unos conocimientos previos planteados en la parte uno, donde aprendemos a usar la consola de mininet para hacer pruebas y modificar el archivo de Python para la configuración de la topología.   

Ahora, con la base del entorno de desarrollo que nos dan para mininet nos plantea una topología, donde debemos modificar para el funcionamiento de esta, por lo que nos encargamos de modificar el controlador, para este planteamos que cada uno de los switches tuvieran un identificador de tal forma que se en funciones se le asigne a cada uno de los dispositivos y este dentro tiene una función.  
 En este caso usamos la misma función pero esta diseño del código nos permite escalar mucho más fácil la red si es requerido, la configuración que tiene este permite todo el tráfico en cualquiera de los puertos, ahora la importancia del switch 21, es que este funciona como un Router, este es la única conexión directa entre No-trust y el servidor, por las especificaciones del proyecto e justamente lo que estamos evitando, por lo que se especifica que este tipo de trafico de 0x800 no se permita, este número nos indica que es tráfico UDP/TCP. 

  Por otra parte, se especifica que el tráfico ICMP (el cual tiene identificador de 1) no fluya entre ninguno de los demás switches si este proviene del No-trust.



# 3. Resultados y Verificación de funcionamiento de la red en Mininet

Para la verificación y el análisis de los resultados revisamos los comandos ofrecidos por el instructor además de los que nos da la Universidad de Washington.  Inicialmente verificamos la configuración de todos los dispositivos, con un dump-flows, en este podemos ver que cada uno de los switches que configuramos (incluido el switch que actúa de Router) están activos en la topología.

<img width="442" alt="image" src="https://github.com/JuanParrado19/ProyectoFinalRedes/assets/88839008/be7fb472-73af-44b7-bcea-c8474462b8c6">

Por otro lado, hicimos un pingall, donde podemos ver que cada dispositivo tiene acceso a los demás, menos el hnotrust, ya que este mediante pings (ICMP) no puede fluir, por lo que gran parte del tráfico total no fluye.   Ademas un iperf entre hnotrust y h10, este tráfico si se permite, y podemos ver que si existe la conectividad esperada, mismo caso para h10 con el servidor, estos también funcionan sin problema alguno.
Por último se verifica la conexión del hnotrust al servidor y vemos que la conexión toca cancelarla, por que queda cargando sin mandar mensaje de confirmación de al menos fallo, por lo que se intuye que no logra conectarse.

<img width="442" alt="image" src="https://github.com/JuanParrado19/ProyectoFinalRedes/assets/88839008/cc4752a0-4c09-4a2c-9f5e-c1c97e828ba1">

# 4. Conclusiones

Podemos concluir de este proyecto que utilizar maquinas virtuales para la creación y montaje de topologías empresariales tiene varios retos a la vista. Ya que tanto la conexión y el simple montaje de una maquina virtual que corra mininet es bastante complejo. 

Viendo el proyecto desde una perspectiva de conocimiento, el hecho de poder crear redes empresariales dentro de una maquina virtual realmente es algo ventajoso, ya que al poder emular todos los componentes de una red dentro de la VM y poder configurar de manera muy concreta el funcionamiento y las reglas que tiene cada uno de los dispositivos, es de gran ayuda para poder comprender como funcionan las redes.

Por otro lado, el hecho de correr mininet dentro de una maquina virtual y configurarlo con POX nos permite configuraciones mucho más concretas ya que el codigo que se debe de escribir tiene que ser muy específico en donde se debe de implementar cada uno de los conocimientos que hemos ido recolectando de las materias de redes. En esta parte del proyecto hubo varios retos para poder cumplir con las especificaciones de la red empresarial, en los cuales implementamos reglas dentro de los dispositivos conectados para impedir tráfico de protocolos específicos.

Por último, los retos presentados dentro de este proyecto fueron grandes, pero a través de la investigación y perspicacia se logró completar cada uno de los requerimientos. Los retos principalmente estuvieron dentro de la configuración de la Virtual Machine para que pudiera correr Mininet, pox, Python y etc. Además, los complementos como PuTTY o Vagrant tuvieron mucho peso en los conocimientos que teníamos que adquirir para poder comprender el funcionamiento de estas herramientas. Además de esto se presentó una gran barrera de conocimientos acerca de programación en Python con Pox y mininet, ya que la mayoría de los comandos eran desconocidos.

# 5.  Referencias
* https://courses-cs-washington-edu.translate.goog/courses/csep561/22sp/projects/project2/?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es-419
* https://courses-cs-washington-edu.translate.goog/courses/csep561/22sp/projects/project1/?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es-419