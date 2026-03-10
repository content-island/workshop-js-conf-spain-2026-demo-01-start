La base de código en la que estás es un proyecto Astro, al que le tienes que configurar Tailwind CSS (Versión 4.X), y daisy, y que esta preparado para leer datos de Content Island (Headless CMS), de hecho hay un proyecto creado que tiene los datos para un sección hero y para una sección de ponentes, y un MCP configurado para que puedas interactuar con la API , así como los skills definidos tanto para consultar la API de Content Island, como para trabajar con arquitectura de Pods que es la que se utiliza en el proyecto.

Necesito que tomes los estilos de esta web: https://www.jsconf.es/, vamos a hacer algo parecido pero muy simplificado, la idea aquí es implementar: una barra de menú harcodeada (no hace falta usar logo, y un menu harcoeado), una sección Hero que si leera de la entrada de Content Island, y una sección de ponentes que también leera de Content Island.

La idea es que el tema de sea casi negro de fondo (#111111), y se use el amarillo que verás en la web (#f7df20) y el color blanco (#ffffff) para textos principales, por ejemplo en el hero el titulo irá en blanco, y el subtitulo en amarillo, también para textos secundarios te puedes plantear usar este gris (#8c8c8c).

El color amarillo, iría por ejemplo en texto como "JSconf", o el subtitulo del hero.

Para el listado de ponentes, fijate como es ta en la web de JSConf:

- Card con bordes redondeados.
- Foto que en parte superior que ocupa todo el espacio.
- Nombre del ponente en amarillo.
- Titulo
- Empresa (si aplica)
- Descripcion.

Mira las fuentes que se usan en https://www.jsconf.es/ para esto

Por otro lado almacena estos valores y fuentes en variables CSS para que sea fácil de reemplazar, y ojo ten en cuenta que hay que configurar estos colores tambien en Daisy.
