# 7 Ámbitos de la Transformación Digital

Una web completa y profesional que presenta los 7 pilares fundamentales de la transformación digital empresarial.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Descripción

Este proyecto presenta una guía visual e interactiva sobre los 7 ámbitos clave que toda organización debe abordar para una transformación digital exitosa:

1. **Estrategia y Liderazgo** - Visión digital y compromiso directivo
2. **Cultura y Personas** - Talento digital y gestión del cambio
3. **Procesos y Operaciones** - Automatización y eficiencia
4. **Tecnología e Infraestructura** - Cloud, seguridad y arquitectura
5. **Datos y Analytics** - Big Data, IA y decisiones data-driven
6. **Experiencia de Cliente** - Customer journey y omnicanalidad
7. **Innovación y Ecosistema** - Open innovation y nuevos modelos

## Características

- Diseño responsive (mobile-first)
- Tema oscuro con efectos glassmorphism
- Animaciones suaves (scroll reveal, hover effects)
- Gradientes neon (cyan, magenta, green, orange)
- SEO optimizado con meta tags completos
- GDPR compliant (cookies, privacidad)
- PWA ready (manifest.json)
- Performance optimizado (.htaccess)

## Estructura de Archivos

```
/
├── index.html                  # Página principal
├── ambito-1-estrategia.html    # Ámbito 1: Estrategia
├── ambito-2-cultura.html       # Ámbito 2: Cultura
├── ambito-3-procesos.html      # Ámbito 3: Procesos
├── ambito-4-tecnologia.html    # Ámbito 4: Tecnología
├── ambito-5-datos.html         # Ámbito 5: Datos
├── ambito-6-cliente.html       # Ámbito 6: Cliente
├── ambito-7-innovacion.html    # Ámbito 7: Innovación
├── contacto.html               # Formulario de contacto
├── aviso-legal.html            # Aviso legal
├── politica-privacidad.html    # Política de privacidad
├── politica-cookies.html       # Política de cookies
├── 404.html                    # Página error 404
├── 500.html                    # Página error 500
├── robots.txt                  # Instrucciones para bots
├── sitemap.xml                 # Mapa del sitio
├── humans.txt                  # Créditos del equipo
├── manifest.json               # PWA manifest
├── .htaccess                   # Configuración Apache
└── README.md                   # Este archivo
```

## Tecnologías Utilizadas

- **HTML5** - Semántico y accesible
- **Tailwind CSS** (CDN) - Framework de utilidades CSS
- **JavaScript Vanilla** - Sin dependencias externas
- **Google Fonts** - Tipografía Inter
- **SVG** - Gráficos vectoriales e iconos

## Instalación

### Opción 1: Servidor Local

1. Clona o descarga el repositorio
2. Abre `index.html` en tu navegador

### Opción 2: Servidor Web (Apache)

1. Sube todos los archivos a tu servidor
2. Asegúrate de que `.htaccess` está habilitado
3. Configura el dominio en los archivos:
   - Reemplaza `tudominio.com` por tu dominio real en:
     - Todos los archivos HTML (meta tags)
     - `robots.txt`
     - `sitemap.xml`

### Opción 3: Servidor Web (Nginx)

Si usas Nginx, crea una configuración equivalente al `.htaccess`:

```nginx
server {
    listen 80;
    server_name tudominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name tudominio.com;
    root /var/www/html;
    index index.html;

    # SSL (configurar certificados)
    # ssl_certificate /path/to/cert.pem;
    # ssl_certificate_key /path/to/key.pem;

    # Gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    # Cache
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Remove .html
    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    # Error pages
    error_page 404 /404.html;
    error_page 500 502 503 504 /500.html;
}
```

## Configuración Pre-Lanzamiento

### Checklist

- [ ] Reemplazar `tudominio.com` por tu dominio real
- [ ] Actualizar datos de contacto en páginas legales
- [ ] Crear y añadir favicons (ver sección Favicons)
- [ ] Crear imagen OG para redes sociales (1200x630px)
- [ ] Configurar Google Analytics (opcional)
- [ ] Verificar en Google Search Console
- [ ] Enviar sitemap a Google y Bing
- [ ] Probar formulario de contacto
- [ ] Verificar HTTPS y redirecciones
- [ ] Probar en móviles y tablets
- [ ] Validar HTML en W3C Validator
- [ ] Probar velocidad en PageSpeed Insights

### Favicons

Necesitas crear los siguientes archivos de favicon:

```
/favicon.ico              # 16x16, 32x32, 48x48 (multi-size ICO)
/favicon-16x16.png        # 16x16
/favicon-32x32.png        # 32x32
/apple-touch-icon.png     # 180x180
/icon-192x192.png         # 192x192
/icon-512x512.png         # 512x512
/og-image.jpg             # 1200x630 (Open Graph)
```

Herramientas recomendadas:
- [RealFaviconGenerator](https://realfavicongenerator.net/)
- [Favicon.io](https://favicon.io/)

### Google Analytics

Para añadir Google Analytics, agrega este código antes de `</head>` en todas las páginas:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## Personalización

### Colores

Los colores principales están definidos como variables CSS:

```css
:root {
    --cyan: #00d4ff;      /* Primary */
    --magenta: #ff00ff;   /* Secondary */
    --green: #00ff88;     /* Accent */
    --orange: #ff6b35;    /* Warning */
}
```

### Contenido Legal

Actualiza los siguientes datos en las páginas legales:

- **Aviso Legal**: Nombre/razón social, NIF, dirección, email
- **Privacidad**: Responsable del tratamiento, finalidades
- **Cookies**: Lista de cookies utilizadas

## Próximos Pasos

1. **Hosting**: Subir a un servidor (Vercel, Netlify, AWS, etc.)
2. **Dominio**: Registrar y configurar dominio personalizado
3. **SSL**: Configurar certificado HTTPS (Let's Encrypt)
4. **Analytics**: Configurar Google Analytics 4
5. **Search Console**: Verificar propiedad y enviar sitemap
6. **Optimización**: Comprimir imágenes, minificar CSS/JS

## Soporte de Navegadores

- Chrome (últimas 2 versiones)
- Firefox (últimas 2 versiones)
- Safari (últimas 2 versiones)
- Edge (últimas 2 versiones)
- Opera (últimas 2 versiones)

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## Créditos

- Creado con [Claude AI](https://claude.ai) de Anthropic
- Estilos con [Tailwind CSS](https://tailwindcss.com/)
- Tipografía [Inter](https://fonts.google.com/specimen/Inter) de Google Fonts
- Iconos SVG personalizados

---

**Hecho con Claude AI**

*"La transformación digital no es solo tecnología, es un cambio profundo en la cultura, los procesos y la estrategia de una organización."*
