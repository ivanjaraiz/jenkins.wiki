Esta es la mágia de docker.. Permite crear servicios bastante fácil con images. Solo necesitas una imagen y entonces

docker pull jenkins/jenkins

Fuente: https://hub.docker.com/r/jenkins/jenkins/

 docker info | grep -i root
// con esto podemos saber donde docker guarda los archivos. 

Descargada la imagen de jenkins ahora run it

***
Instalado, lo siguiente es: 
vi docker-compose.yml
..
version: '3' , es la versión de docker compose

***

Interesante esto de que: 

$path 

si ponemos $PWD como variable de entorno representa lo mismo. 
Para probarlo, podemos hacer un echo. 