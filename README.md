# GIT
## Pasos
1. **Inicializar un repositorio**
``` bash
    git init
```
2. **Configuramos el usuario**
🛑 Primero configurar el usuario
``` bash
    git config --global user.name "Jonathan Cruz"
    git config --global user.email jonathan.cruz@dv.com.ar
```

3. **Agregamos los archivos**
``` bash
    git add <archivo>
    git add .
```
4. **Realizamos el commit**
``` bash
 git commit -m "Nombre del cambio"
```

5. **Vínculamos con GitHub**
``` bash
    git remote add origin <url_repositorio>
```


6. **Subimos los commits a GitHub**
``` bash
    git push origin <rama> 
```