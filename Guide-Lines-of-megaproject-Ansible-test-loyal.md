# Manual de estilo de megaproject Ansible tests

## Variables
1.- Variables locales en minusculas. ej. variable_local  
2.- Variables Gobales en mayusculas. ej. VARIABLE_GLOBAL  
3.- Separaciones con guiones bajos  
4.- 1ro tipo de servicio/funcionalidad y 2do nombre localización/nombre_de_host/whatever  
5.- separación entre las llaves y la variable {{ variable }}  


## playbooks  
1.- inicio de los archivos con "---"  
2.- final de los archivos con "..."  
3.- Nombrado del playbook: descripcion_ambito.yml  
4.- Comentarios con dos "#" y un espacio.  
5.- Booleanos siempre en string "True" or "False"  

## Workflow
1.- Mirar en:  https://guides.github.com/introduction/flow/
2.- Los viernes no se permiten commits de producción.


## Tests
0.- Probamos en desarrollo.  
1.- Probamos en test  
2.- Probamos en pre  
3.- Pasamos a pro  