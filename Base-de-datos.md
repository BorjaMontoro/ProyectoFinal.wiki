Esta base de datos tiene como objetivo almacenar información relacionada con usuarios, anuncios, servicios y horarios.

La tabla Usuarios tiene los campos id (identificador único), nombreEmpresa, nombre, apellidos, correo (único), teléfono (único), password y esEmpresa (booleano que indica si el usuario es una empresa o no).

La tabla Anuncios tiene los campos id (identificador único), idUsu (clave foránea que referencia al usuario que creó el anuncio), tipo, y dirección.

La tabla Servicios tiene los campos id (identificador único), idAnuncio (clave foránea que referencia al anuncio al que pertenece el servicio), nombre, duración y precio.

Las tablas HorarioLunes, HorarioMartes, HorarioMiercoles, HorarioJueves, HorarioViernes, HorarioSabado y HorarioDomingo tienen los campos id (identificador único), idAnuncio (clave foránea que referencia al anuncio al que pertenece el horario), horaInicio y horaFin.

![Diagrama base de datos](https://user-images.githubusercontent.com/95937006/228921833-6dd801a9-c15e-48db-90b7-5f984de4d28a.jpg)

La estructura de estas tablas permite registrar información detallada sobre los usuarios, los anuncios y los servicios que ofrecen las distintas empresas, así como los horarios que tienen las diferentes empresas. También se establecen relaciones entre las tablas mediante claves foráneas, lo que permite hacer consultas y obtener información relacionada de forma eficiente.