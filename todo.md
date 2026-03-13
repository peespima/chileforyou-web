# chileforyou.ai - Project TODO

## Base de Datos y Esquema
- [x] Crear tabla `operators` (operadores de tours)
- [x] Crear tabla `tours` (catálogo de tours)
- [x] Crear tabla `bookings` (reservas)
- [x] Crear tabla `booking_items` (items de reserva)
- [x] Crear tabla `commissions` (registro de comisiones)
- [x] Ejecutar migraciones SQL

## Backend - Procedures y Routers
- [x] Crear procedures para operadores (listar, obtener)
- [x] Crear procedures para tours (listar, obtener detalle)
- [x] Crear procedures para reservas (crear, listar, obtener)
- [x] Crear procedures para comisiones (calcular)
- [x] Crear procedure para enviar notificaciones por email
- [x] Crear procedure para chat con IA (asistente multilingüe)

## Frontend - Estructura General
- [x] Configurar navegación principal y rutas
- [x] Crear layout responsive con header y footer
- [x] Implementar selector de idioma visible
- [x] Crear página Home con hero banner
- [x] Crear página de catálogo de tours
- [x] Crear página de detalle de tour
- [x] Crear página de carrito de compra
- [x] Crear página de checkout
- [ ] Crear página de confirmación de reserva
- [x] Crear página Sobre Nosotros
- [x] Crear página de Contacto

## Multilingüismo
- [x] Implementar sistema de traducción (i18n)
- [x] Traducir contenido a: Español, Inglés, Portugués, Francés, Alemán
- [x] Crear selector de idioma en header
- [x] Persistir idioma seleccionado en localStorage

## Asistente de IA
- [x] Integrar API de OpenAI (GPT-4.1-mini)
- [ ] Crear componente de chatbot
- [x] Implementar soporte multilingüe en el chat
- [x] Entrenar contexto de IA con información de tours y zona lacustre

## Carrito de Compra
- [x] Implementar lógica de carrito (agregar, eliminar, actualizar)
- [x] Crear UI del carrito
- [x] Implementar cálculo de totales
- [x] Persistir carrito en localStorage

## Sistema de Comisiones
- [x] Implementar cálculo de comisiones (porcentaje configurable)
- [x] Mostrar desglose de comisión en checkout
- [x] Guardar información de comisión en base de datos

## Notificaciones por Email
- [ ] Configurar servicio de email
- [ ] Crear template de email para dueño de chileforyou.ai
- [ ] Crear template de email para operador del tour
- [ ] Implementar envío automático al completar reserva

## Imágenes y Contenido
- [x] Descargar imágenes de la zona lacustre de Chile (Unsplash)
- [x] Crear datos de ejemplo de tours (Politur y otros operadores)
- [x] Subir imágenes a CDN

## Diseño y Estilos
- [x] Definir paleta de colores profesional
- [x] Configurar tipografía
- [x] Crear componentes UI reutilizables
- [x] Implementar diseño responsive
- [x] Agregar animaciones y transiciones

## Correcciones de Lógica de Precios
- [x] Remover desglose de comisión visible para turistas
- [x] Mostrar precio total completo (100%) en carrito
- [x] Mostrar precio total completo (100%) en checkout
- [x] Mantener comisión como cálculo interno en backend

## Preparación para Stripe
- [x] Documentar estructura de integración Stripe
- [x] Preparar endpoints para webhook de Stripe
- [x] Crear estructura de datos para pagos

## Testing
- [ ] Escribir tests para procedures de backend
- [ ] Escribir tests para componentes críticos
- [ ] Validar flujo de compra completo
- [ ] Probar multilingüismo
- [ ] Probar asistente de IA

## Deployment
- [ ] Crear checkpoint final
- [ ] Verificar todas las funcionalidades
- [ ] Desplegar en Manus

## Multilingüismo Completo - Corrección
- [x] Crear archivo de traducciones completo con todos los idiomas
- [x] Traducir nombres de todos los tours a 5 idiomas
- [x] Traducir descripciones de tours a 5 idiomas
- [x] Traducir detalles de tours (duración, dificultad, etc.) a 5 idiomas
- [x] Traducir todos los botones y etiquetas a 5 idiomas
- [x] Traducir formularios (checkout, contacto) a 5 idiomas
- [x] Traducir mensajes de error y éxito a 5 idiomas
- [x] Actualizar ToursCatalog.tsx para usar traducciones
- [x] Actualizar TourDetail.tsx para usar traducciones
- [x] Actualizar Cart.tsx para usar traducciones
- [x] Actualizar Checkout.tsx para usar traducciones
- [x] Actualizar Contact.tsx para usar traducciones
- [x] Actualizar Home.tsx para usar traducciones
- [x] Verificar que TODO cambia al seleccionar idioma


## Selector de Fecha/Calendario para Tours
- [x] Actualizar esquema de base de datos para incluir fecha en booking_items
- [x] Crear componente de calendario para seleccionar fecha en TourDetail
- [x] Actualizar hook useCart para incluir fecha en items del carrito
- [x] Actualizar TourDetail.tsx para mostrar selector de fecha
- [x] Actualizar Cart.tsx para mostrar fechas seleccionadas
- [x] Actualizar Checkout.tsx para mostrar fechas de tours
- [ ] Incluir fechas en los detalles de reserva enviados a la base de datos
- [ ] Incluir fechas en los emails de notificación
- [x] Traducir etiquetas de fecha a 5 idiomas


## Selector de Punto de Recogida
- [x] Actualizar esquema de base de datos para incluir pickupPoint en booking_items
- [x] Actualizar tipo CartItem para incluir pickupPoint y hotelName
- [x] Crear dropdown de puntos de recogida en TourDetail.tsx
- [x] Mostrar campo de texto condicional para Hotel
- [x] Actualizar Cart.tsx para mostrar punto de recogida
- [x] Actualizar Checkout.tsx para mostrar punto de recogida
- [x] Traducir opciones de recogida a 5 idiomas
- [x] Validar que se seleccione punto de recogida antes de agregar al carrito
- [ ] Incluir punto de recogida en detalles de reserva en base de datos
