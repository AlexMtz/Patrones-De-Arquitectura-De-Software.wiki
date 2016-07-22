# Requisitos Previos
### Realizar antes de la ejecución del código  
Antes de ejecutar el código es necesario realizar las siguientes configuraciones:    
1. Instalar Erlang  
2. Instalar RabbitMQ  
3. Instalar pika

#### Instalar Erlang  
Para instalar Erlang primero debemos agregar el repositorio donde se encuentra el código fuente de Erlang:  
`wget https://packages.erlang-solutions.com/erlang-solutions-1.0-1.noarch.rpm`  
después es necesario obtener los paquetes necesarios para la instalación:  
`rpm -Uvh erlang-solutions-1.0-1.noarch.rpm`  
y al final ejecutamos el comando indicado para realizar la instalación de Erlang:  
`sudo dnf install erlang`  

#### Instalar RabbitMQ
Para instalar RabbitMQ deberemos dirigirnos a la página oficial de RabbitMQ: `https://www.rabbitmq.com/install-rpm.html` descargar e instalar el paquete rpm tal cual se realizo en al instalar Erlang.  
Una vez instalado RabbitMQ en nuestro sistema, deberemos configurarlo para habilitar la interfaz de administración desde el navegador utilizando el siguiente comando: `sudo rabbitmq-plugins enabled rabbit_management`.

###