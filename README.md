# Manuales del Sistema de Gestión Integral

## Fundación Regalando Sonrisas

Esta carpeta contiene dos manuales HTML independientes, consultables sin conexión ni dependencias externas:

```text
manuales/
├── usuario/
│   ├── index.html
│   └── styles.css
├── tecnico/
│   ├── index.html
│   └── styles.css
└── README.md
```

## Despliegue en GitHub Pages

El sitio se publica con el flujo `.github/workflows/pages.yml` en cada push a `main`.

1. En el repositorio: **Settings → Pages → Build and deployment → Source: GitHub Actions**. Se requieren permisos de administrador para cambiar esta configuración.
2. Haga push a `main` o, después de configurar Pages, ejecute **Desplegar en GitHub Pages** desde **Actions → Run workflow**.
3. URL resultante:
   - Inicio: `https://chaemendoza.github.io/manuales-fundacion-regalando-sonrisas/`
   - Usuario: `.../usuario/`
   - Técnico: `.../tecnico/`

Las rutas son relativas, por lo que funcionan bajo el subdirectorio del repositorio. Si agrega imágenes, guárdelas en `capturas/` (se publica automáticamente) y use `../capturas/...` desde los manuales.

Si el flujo falla en `Configure GitHub Pages` con `Not Found`, compruebe que Pages esté habilitado y que la fuente sea **GitHub Actions**, y vuelva a ejecutar el flujo. Una publicación anterior puede seguir visible aunque una ejecución haya fallado. Si el error persiste, revise los permisos del repositorio y las restricciones del plan u organización. No es necesario añadir un token personal para este flujo.

## Cómo abrirlos

Abra directamente uno de los archivos siguientes en un navegador moderno:

- `usuario/index.html`: guía de uso para cuentas aprobadas y administradores.
- `tecnico/index.html`: arquitectura, configuración, despliegue, seguridad y mantenimiento.

Ambos manuales incluyen navegación interna, diseño adaptable e instrucciones de impresión. Seleccione **Exportar a PDF** en la portada del manual y, en el diálogo del navegador, elija **Guardar como PDF**. El documento está preparado en A4, oculta la navegación lateral al imprimir y ajusta las capturas para conservar sus proporciones. Para mantener los colores y fondos, active la opción de imprimir fondos si el navegador la ofrece.

## Alcance documentado

### Manual de usuario

- Portal público, términos y política de privacidad.
- Registro, aceptación legal, inicio de sesión, estado de cuenta y recuperación de contraseña.
- Diferencia entre usuario aprobado y administrador aprobado.
- Panel, beneficiarios, donaciones/donantes, voluntarios, actividades, solicitudes, documentos, reportes, perfil y administración.
- Búsquedas, filtros, archivo lógico, respaldos de donaciones, carga documental y exportaciones.
- Errores habituales, seguridad, cierre de sesión y preguntas frecuentes.

### Manual técnico

- Arquitectura por capas y composición con Firebase.
- Tecnologías, estructura, rutas, módulos, colecciones y entidades.
- Autenticación, perfiles, estados, roles, Custom Claims y Security Rules.
- Cloud Functions, bootstrap administrativo, emuladores y servicios externos.
- Instalación, ejecución local, pruebas, compilación y despliegue.
- Errores, auditoría, mantenimiento, solución de problemas y pendientes.

## Contraste entre documentación e implementación

La redacción se basó primero en el código y después se contrastó con `docs/`. Se identificaron estas diferencias o límites:

1. La documentación arquitectónica histórica menciona `volunteer` y `authorized_staff` como conceptos preliminares. El enrutamiento y la matriz implementados distinguen de forma operativa `admin` y `user`; no se atribuyeron permisos a los tipos reservados.
2. El README anuncia que algunos flujos aún evolucionan. Los componentes auditados sí cargan y escriben datos mediante servicios de Firestore; los filtros son locales. Se documentó lo observado sin asumir módulos puramente demostrativos.
3. `donors` y `requests` están presentes en reglas y componentes, aunque algunos resúmenes arquitectónicos no los enumeran de forma completa.
4. Existe exportación en el módulo de reportes (impresión/PDF, CSV y XLS). No se verificó exportación general en el resto de módulos.
5. El código y reglas de Storage limitan tamaño, pero no se observó una validación de tipo MIME equivalente en `storage.rules`.
6. Las Cloud Functions y el bootstrap están implementados, pero el repositorio no permite demostrar que estén desplegados en el entorno real. Este estado se deja como verificación manual.
7. No existe en el alcance auditado una política o herramienta versionada de respaldo/restauración.
8. Los documentos legales aún contienen datos o procedimientos institucionales pendientes; no fueron completados con información no verificada.
9. La política de aceptación legal todavía no notifica o bloquea automáticamente cuando cambia la versión vigente.

## Información pendiente de verificación externa

- Estado real de Authentication, dominios autorizados y plantillas de correo en Firebase Console.
- Restricción de la API key web por referenciadores y APIs en Google Cloud.
- Reglas, Functions, Storage y Hosting desplegados en el proyecto de destino.
- Cuotas, plan de facturación, respaldos, retención y procedimientos de recuperación.
- Datos institucionales o legales pendientes en los textos públicos.
- Fórmulas oficiales e interpretación institucional de los indicadores.

## Capturas

Las capturas `USER-CAP-01` a `USER-CAP-15` están incorporadas junto a sus procedimientos en
`usuario/index.html`; sus imágenes están en `usuario/img/`. Las capturas técnicas `TECH-CAP-01`
a `TECH-CAP-03` están incorporadas en `tecnico/index.html` y sus imágenes están en `tecnico/img/`.
`TECH-CAP-04` sigue pendiente; cuando esté disponible, agréguela en `tecnico/img/` y enlácela
desde el espacio correspondiente en el manual. Mantenga el identificador en la leyenda y agregue
un texto `alt` descriptivo.

Ejemplo para una captura técnica:

```html
<div class="screenshot-area">
  <img
    src="img/TECH-CAP-01.png"
    alt="Vista general del sistema en el entorno de demostración"
  />
</div>
```

Compruebe lectura, contraste, anchura e impresión. No use datos personales reales; anonimice
identificadores, contactos, direcciones y valores antes de agregar una captura.

## Validación documental

Los manuales fueron elaborados para que los enlaces internos apunten a identificadores existentes, los estilos se carguen mediante rutas relativas y no se requieran scripts, fuentes o bibliotecas externas. La verificación técnica final y el resultado se registran en la entrega del trabajo.
