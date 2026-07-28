## Introducción
Esta es una introducción sobre cómo construir una aplicación funcional de Node.js con Ember.js, socket.io, passport, y desplegarla en Heroku. Estoy utilizando esto para mis proyectos personales.

## Primeros Pasos

* Obtén [brunch.io](brunch.io). instrucciones [aquí](http://blog.stevenlu.com/2012/05/04/brunchio-on-mac-osx/)
* Crea un proyecto de brunch. 

		$-> brunch new <name of your project> --skeleton git://github.com/octapus/Brunch-Ember-Socket.io

* Obtén las dependencias para el proyecto
		
		$-> npm install
	Se compilará automáticamente después de la instalación.
	
* Ejecuta el servidor y monitorea el proyecto

		$-> brunch watch -server
		
* Luego puedes revisar tu navegador 
		
		 http://localhost:3333
	Obtendrás algo como esto en el símbolo del sistema:
		
		info  - socket.io started
		--- app listening on http://0.0.0.0:3333
		10 Apr 01:05:22 - info: compiled in 355ms
		   debug - served static content /socket.io.js
		   debug - client authorized
		   info  - handshake authorized xuGzgI4UBwYG-hzPVX18
		   debug - setting request GET /socket.io/1/websocket/xuGzgI4UBwYG-hzPVX18
		   debug - set heartbeat interval for client xuGzgI4UBwYG-hzPVX18
		   debug - client authorized for
		   debug - websocket writing 1::
	Esto significa que tienes una conexión de socket.io con tu cliente.
	
## Despliegue en Heroku
* Puedes desplegar esto en heroku en este punto. Asegúrate de tener heroku instalado o sigue las instrucciones [aquí](https://toolbelt.heroku.com/).

	Lo mejor es probar tu aplicación localmente antes de desplegarla en heroku:	
	
		$-> brunch build
		
		$-> foreman start


* Para este punto, deberías tener un repositorio remoto de heroku añadido a tu git. Haz commit de tus cambios en tu rama master de git. Luego, haz push a tu repositorio remoto de heroku.

		$-> git push heroku master

* Abre tu aplicación 

		$-> heroku open


## Librerías
[Brunch](bunch.io) - Ensamblador de aplicaciones para apps HTML5.

[CoffeeScript](http://coffeescript.org/) - Anotaciones de JavaScript.

[Express](http://expressjs.com) - Framework de aplicaciones web.

[Socket.Io](http://socket.io) - WebSocket para aplicaciones en tiempo real.

[Passport](http://passportjs.org) - Autenticación para Node.js.

## Leer más
Por favor, sigue la [página de la Wiki](https://github.com/octapus/Brunch-Ember-Socket.io/wiki)
para una guía más detallada.
