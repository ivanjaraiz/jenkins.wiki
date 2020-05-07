Siempre que trabajamos con jenkins, estamos dentro del contenedor definido. 
Importante añadir los plugins faltantes!!

docker exec -ti jenkins bash // con este comando nos metemos en el contenedor docker. 

Ej: como ejecutar un comando con echo en el contenedor docker-jenkins

echo "Current date is $(date)"  // siendo date el comando 

ej: tenemos como usar el comando whoami

echo "Current user is $(whoami)"
