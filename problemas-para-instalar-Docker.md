fuente principal: 

https://docs.docker.com/engine/install/centos/

daba errores, solucionados con estas fuentes: 

https://vexpose.blog/2020/04/02/installation-of-docker-fails-on-centos-8-with-error-package-containerd-io-1-2-10-3-2-el7-x86-64-is-excluded/

https://stackoverflow.com/questions/59363640/docker-error-transaction-check-error-in-red-hatç

***
Sabemos que: 
usermod permite modificar cositas de usuarios. 

con whoami sabemos el usuario. 

Lo que se hace, es el usuario ivan, pertenezca al grupo docker. 

sudo usermod -aG docker ivan

cerramos y abrimos de nuevo la conexión ssh con docker. 