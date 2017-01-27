#Taller Vertical 2017 
##ISC-LIN  

### Integrantes
Héctor Arreola
Michelle Martinez Lopez
Daniel Contreras
Juan Pablo Ramirez
Gerardo Alapizco
Paola Vázquez Casillas
Danny Martínez
Héctor Hurtado
Luis Gonzalez

A lo largo de esta semana aumentamos la eficacia y la eficiencia de los tramites necesarios para ser un turista con fines médicos. En el Centro Médico Puerta de Hierro, existian muchos pasos que necesitaban de mucho trabajo humano. Lo que realizamos es una aplicación que le permite al paciente tener una comunicación constante con el centro médico al poder ver el status de su solicitud. De la misma manera, también podrá ver los atractivos de la región así como recomendaciones en la zona. 

## Estructura para Base de Datos (JSON en Google Firebase)
```
{
  "doctors" : [ {
    "area" : "Oncology",
    "cedula" : "2514789",
    "nombre" : "Marco Antonio Herrera"
  } ],
  "users" : {
    "RCaaNtxzs7QVlwPsASrXFYSelCD2" : {
      "agenda" : {
        "caso" : {
          "mensaje" : "",
          "status" : "false"
        },
        "evento" : {
          "cirugia" : "",
          "doctor" : ""
        },
        "historial" : {
          "status" : "false"
        },
        "postop" : {
          "receta" : "",
          "recomendaciones" : ""
        },
        "preparacion" : {
          "fechaOficial" : "",
          "recomendaciones" : ""
        },
        "validacion" : {
          "admitido" : "No",
          "observaciones" : "",
          "status" : "false"
        }
      },
      "datos" : {
        "dob" : "19/11/1993",
        "email" : "juanpaguerra090@me.com",
        "evento" : "Orthopedia",
        "nombre" : "Juan Pablo",
        "origen" : "Guadalajara",
        "psw" : ""
      }
    }
  }
}
```

## Bitácora de Avance
#### Lunes
* Planeación del proyecto y asentamiento de ideas. 
* Familiarización con Ionic 
* Implementación Inicial (Primeras pruebas)
* Dinámica de Integración. 

#### Martes
* Creación de pantalla de inicio de sesión 
* Creación del proyecto en Firebase
* Primeros intentos de comunicación Firebase <-> Ionic. 

#### Miércoles
* Front-End Terminado
* Comunicación exitosa Firebase <-> Ionic. 

#### Jueves
* Implementación de Firebase Authentication con correo/contraseña
* Implementación de motor de búsqueda en AngularJS dentro de Firebase 
* Creación de contenido
* Integración de Google Maps API en el proyecto. 

#### Viernes
* The Pitch. 

## Fotos. 

## Actividades por integrante o el equipo en general. 

* IONIC2 Framework 
* Google Maps API
* Google Analytics
* AngularJS
* Google Firebase

## Profesores y Mentores que aportaron ideas y/o asesoría. 

###### ISC
* Edgar Gerardo Salinas
* Ken Bauer
* Martín Moscosa
* Yolanda Cham Yuen. 

###### LIN
* Pille Kustala
* Eileen Marie Daspro

Graphics Designed by Freepik.com