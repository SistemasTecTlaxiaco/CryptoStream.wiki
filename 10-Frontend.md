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

2. Posteriormente, se asigna un nombre al proyecto.  
3. Después, seleccionamos el tipo de framework.  
4. A continuación, se muestran los comandos que debemos ejecutar, empezando por direccionar la carpeta.  
5. Se procede a abrir el proyecto en Visual Studio Code.  
6. Luego, instalamos lo que falta para el proyecto en Vue.  
7. Enseguida, levantamos o empezamos a correr el proyecto que se ha creado, aclarando que este proyecto solo muestra lo básico de Vue ya que es la creación apenas.

## REGISTRO DE LA BILLETERA:

## CONEXIÓN CON EL FRONTEND:
