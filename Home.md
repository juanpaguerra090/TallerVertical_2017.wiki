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

Throughout this week, we improved efficiency and efficacy of the process of getting involved in medical tourism. At centro Médico Puerta de Hierro, there were a lot of steps needed to accomplish this. And not only steps, but also a lot of workforce was involved. So we realized that they needed an application that could provide access to all patients information. But this solution is a two-way solution. It is available for a relation between the patient and the medical team. Using real-time technology we are able to provide instant feedback to the steps the patient needs to do. When the initial request is submitted, the medical team at the hospital receives an e-mail with the details of the patient including his/her clinical history and contact details. 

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