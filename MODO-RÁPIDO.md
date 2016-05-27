### 1.- Desde Putty:  

Debemos asegurarnos de estar en la ruta correcta (/home/bitnami), para ello poner en el terminal:  
```
$ cd   
$ pwd          

nos llevará a /home/bitnami  
```

### 2.- Descargamos una sola vez el script para crear la estructura de la web y BD  

```
$ wget https://raw.githubusercontent.com/manviny/EC2/master/PwScripts.sh && sudo chmod +x PwScripts.sh  && ./PwScripts.sh  
```

### 3.- Luego crear la web:

Poner en el terminal:  

``` 
$ sudo ./creaPW.sh **miweb** **dbpass**  
```
(miweb es el nombre de la web que vamos a crear y dbpass es la contraseña de bitnami)  