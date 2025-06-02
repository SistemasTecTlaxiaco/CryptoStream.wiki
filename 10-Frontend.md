## OBJETIVO

El propósito de esta práctica es construir una interfaz web eficiente que facilite la interacción con contratos inteligentes en la red Stellar, empleando herramientas modernas como Vue 3, Vite, Freighter Wallet y el SDK de Stellar. El sistema estará orientado a creadores de contenido, permitiéndoles vincular su billetera digital, registrar sus obras en la blockchain y acceder a la información de forma segura, transparente y descentralizada.

## MATERIALES UTILIZADOS:

- Software de Visual Studio Code  
- WSL de Linux para Windows  
- Ubuntu 20.04 LTS  
- Conexión a Internet  
- Equipo de cómputo  
- GitHub  
- Software de Soroban (Stellar)

## DESCRIPCIÓN DEL PROYECYO:

Este proyecto consiste en una aplicación web desarrollada con **Vue 3** y utilizando el entorno de desarrollo **Vite**, pensada para establecer comunicación con la red blockchain de **Stellar** a través de un contrato inteligente previamente desplegado. 

La interfaz permite a los usuarios:

- Conectarse con su billetera **Freighter** como método de autenticación.
- Visualizar su dirección pública y consultar el saldo disponible en **XLM (lumens)**.
- Gestionar contenido digital mediante funciones como:
  - Subir nuevos videos a la blockchain como prueba de autoría.
  - Visualizar los videos que han registrado previamente.
  - Eliminar contenido de su perfil si así lo desean.
- Acceder a la información de su cuenta personal.
- Cerrar sesión de manera segura.

Estas funcionalidades se logran integrando:

- `@stellar/stellar-sdk`, para interactuar con la red Stellar.
- `@stellar/freighter-api`, para la conexión directa con la billetera Freighter.
- Componentes de **Bootstrap**, que ofrecen una interfaz intuitiva, adaptable y visualmente ordenada.

Más allá del desarrollo técnico, este proyecto también tiene un objetivo educativo: **aprender a aplicar tecnologías modernas de desarrollo web frontend en un caso real**, utilizando **blockchain pública** para ofrecer a los creadores de contenido **mayor control, transparencia y seguridad sobre sus obras digitales**.

## CREACIÓN DEL FRONTEND:

1. Como primer paso, creamos el proyecto.  
![image](https://github.com/user-attachments/assets/98501c76-908a-44bf-b2c6-62f382a32cf3)

2. Posteriormente, se asigna un nombre al proyecto.  
![image](https://github.com/user-attachments/assets/6860d863-e263-41b3-b669-d5338d90b251)


3. Después, seleccionamos el tipo de framework.  
![image](https://github.com/user-attachments/assets/86c42891-bd7e-4683-a658-afad9537f892)


4. A continuación, se muestran los comandos que debemos ejecutar, empezando por direccionar la carpeta. 
![image](https://github.com/user-attachments/assets/230dfedd-df25-4427-8e82-e6d688e7bc41)

 
5. Se procede a abrir el proyecto en Visual Studio Code. 
![image](https://github.com/user-attachments/assets/e843cf0c-243d-44c4-a4c3-05cedb1d1d83)

 
6. Luego, instalamos lo que falta para el proyecto en Vue.  
![image](https://github.com/user-attachments/assets/be8004ed-c944-4a74-a7c0-659812dc7c46)


7. Enseguida, levantamos o empezamos a correr el proyecto que se ha creado, aclarando que este proyecto solo muestra lo básico de Vue ya que es la creación apenas.
![image](https://github.com/user-attachments/assets/509e8568-300b-433a-aafc-32f9f7da5983)


## REGISTRO DE LA BILLETERA:

1. Primero, localizamos e instalamos la extensión necesaria. 
![image](https://github.com/user-attachments/assets/c2e8b8e0-841f-4af1-b3e5-9da7484a8215)

 
2. Después, le damos en **añadir al navegador** para agregar la extensión a nuestro navegador.  
3. Posteriormente, tenemos que registrarnos, y si no, por lo tanto, creamos una nueva billetera.  
4. Luego, se crea una contraseña y se confirma.  
5. Enseguida, se activa la parte de recuperación, por si existe el caso de olvidar la contraseña.  
6. Mientras seguimos con el proceso, nos muestra palabras semilla y tenemos que guardarlas.  
7. Después de seleccionar las palabras semilla, ahora nos pide ingresarlas en orden para verificar que coincidan.  
8. Después, se muestra el mensaje de que se ha creado correctamente una cuenta en la billetera.  
9. Posteriormente, se puede apreciar la billetera sin fondos aún, pero en una red que no es la de pruebas.  
10. Luego, se cambia la billetera a la red de prueba, que es **Testnet**.  
11. Ahora, nos proporciona cuál es nuestra cuenta.  
12. Se le agrega fondos a nuestra cuenta en el laboratorio de Stellar, en la parte de **Cuenta → Cuenta de fondos**, agregamos el código que nos dio en el paso anterior y le damos en **Obtener lúmenes**.  
13. Finalmente, verificamos en la billetera y se debe mostrar que ya tenemos lúmenes de fondos.

## CONEXIÓN CON EL FRONTEND:

1. A continuación empezamos por la conexión.  
2. Posteriormente, se crea un formulario sobre un card y utilizamos inputs para ingresar los datos, mostrándose de la siguiente forma.  
3. Por último, se realizan dos transacciones de prueba.

