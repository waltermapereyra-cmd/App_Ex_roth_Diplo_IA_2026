# Sistema de Gestión - Ex-Roth Industrial

¡Bienvenido al **Sistema de Gestión de Ex-Roth Industrial**! Esta es una plataforma web integral de planificación y administración de recursos (ERP) diseñada específicamente para coordinar y optimizar todos los procesos comerciales, logísticos y financieros de la empresa en tiempo real.

Link de acceso web: https://sistema-de-gesti-n-ex-roth-v2.vercel.app/
Usuario: walterp 
Password: 3286
---

## 📋 ¿Qué hace esta aplicación?

La aplicación consolida en una única interfaz de alta fidelidad visual todos los eslabones de la cadena de valor de **Ex-Roth Industrial**:
1. **Control de Inventario**: Monitoreo de existencias, cálculo de stock mínimo y alertas automáticas de stock crítico.
2. **Gestión de Contactos**: Base de datos unificada de clientes y proveedores con email oficial, plazos de pago y condiciones comerciales.
3. **Flujo de Ventas**: Creación de presupuestos/cotizaciones, conversión automática a pedidos de ventas y asignación de números de orden de compra oficial del cliente.
4. **Flujo de Abastecimiento**: Generación de órdenes de compra a proveedores y control de ingresos de mercadería.
5. **Logística y Despacho**: Emisión de remitos de despacho de mercadería vinculados a pedidos de venta vigentes.
6. **Módulo de Facturación**: Facturación de ventas con conversión automática basada en el tipo de cambio oficial BNA (Banco Nación Argentina).
7. **Control Financiero**: Planificación de flujo de caja (*Cash Flow*) histórico y proyectado, junto con análisis de márgenes de ganancia y P&L (*Pérdidas y Ganancias*).
8. **Analíticas Avanzadas**: Gráficos interactivos en 3D para cotizaciones, líneas de sintonía para el ciclo comercial, rendimiento operativo e informes de rotación de productos.
9. **Asistente de IA Incorporado**: Un agente virtual inteligente capaz de responder preguntas en lenguaje natural sobre stock, ventas, deudas y estado general de la empresa.

---

## 🎯 ¿Para qué sirve?

El sistema está diseñado para:
* **Eliminar planillas dispersas**: Centraliza la información operativa para evitar discrepancias de datos.
* **Agilizar la toma de decisiones**: Provee analíticas visuales directas sobre el estado financiero actual (ingresos, egresos, rentabilidad).
* **Prevenir quiebres de stock**: Alertas visuales inmediatas cuando un producto clave cae por debajo del nivel de seguridad.
* **Controlar la facturación y divisas**: Permite trabajar con cotizaciones multimonedas integrando de forma nativa el valor del dólar oficial actualizable.
* **Automatizar consultas rutinarias**: Permite a cualquier usuario administrativo consultar bases de datos complejas simplemente chateando con el agente inteligente de IA.

---

## 🛠️ Estructura de Módulos (¿Cómo usarla?)

El sistema se divide en pestañas accesibles desde el panel superior:

### 1. 📊 Panel de Analíticas
* Muestra métricas clave en la cabecera (Monto total cotizado, facturación mensual, órdenes aceptadas, alertas de stock crítico).
* Incluye un **gráfico de comparación de presupuestos (con barras 3D estilizadas)** y el **gráfico de Ciclo Comercial (de líneas)** para analizar la evolución temporal del ingreso de pedidos y facturación.
* Cuenta con un widget dinámico del **tipo de cambio oficial de USD** que muestra la cotización del dólar oficial del Banco Nación en tiempo real junto con la fecha de la última actualización.

### 2. 📦 Productos e Inventario
* Catálogo de productos con código, SKU, categoría y descripción.
* Permite ajustar precios de venta, costos de insumos, márgenes esperados y niveles de stock mínimo.
* Identifica rápidamente artículos con stock en niveles críticos (menor o igual a 5 unidades).

### 3. 👥 Proveedores y Clientes
* Registro de razones sociales, CUIT, direcciones, emails oficiales de contacto y notas específicas de relación comercial.

### 4. 📄 Presupuestos / Cotizaciones
* Emisión y edición de presupuestos comerciales detallados.
* Permite seleccionar el cliente, productos, cantidades, aplicar descuentos comerciales específicos y fijar plazos de pago.
* Permite cambiar el estado de la cotización (Borrador, Enviada, Aceptada, Rechazada).

### 5. 🛒 Pedidos de Clientes
* Cuando un cliente acepta una cotización, esta se transforma en un **Pedido de Ventas**.
* Aquí se puede registrar el número de **Orden de Compra Oficial** provisto por el cliente, junto con el plazo de entrega pactado y observaciones operativas.

### 6. 🚚 Despacho (Remitos)
* Vincula los pedidos pendientes para generar los remitos oficiales de entrega.
* Asegura el control físico de salida de mercadería y actualiza el stock correspondiente.

### 7. 🧾 Facturas y Cobranzas
* Registra comprobantes de facturación vinculados a la normativa comercial, garantizando la conversión homologada al tipo de cambio del momento.

### 8. 💸 Flujo de Caja y P&L
* **Cash Flow**: Permite programar ingresos y egresos de caja para tener previsibilidad financiera semana a semana o mes a mes.
* **Pérdidas y Ganancias (P&L)**: Muestra el balance general comparando costos operativos, costo de mercadería vendida (COGS) e ingresos netos de ventas para determinar el margen neto real.

### 9. 🤖 Agente IA
* Un chatbot potenciado por inteligencia artificial.
* **¿Cómo se usa?** Escribe preguntas directas como: 
  * *"¿Qué productos están en stock crítico?"*
  * *"Listar las cotizaciones enviadas al cliente Siderar"*
  * *"¿Cuál es nuestro margen de ventas este mes?"*
* El asistente procesará la información y te dará un resumen detallado al instante.

---

## 💡 Flujo de Trabajo Recomendado

Para sacarle el máximo provecho a la aplicación, sigue este flujo comercial típico:

1. **Configuración Inicial**: Asegúrate de tener cargados tus productos clave en **Productos**, y tus clientes frecuentes en **Proveedores y Clientes**.
2. **Ciclo Comercial de Venta**:
   * Genera un borrador en **Presupuestos / Cotizaciones**.
   * Una vez que el cliente da el visto bueno, cambia el estado de la cotización a **Aceptada**.
   * Dirígete a **Pedidos de Clientes** para coordinar la entrega y vincular la Orden de Compra formal.
   * Emite el **Remito de Despacho** correspondiente cuando la mercadería salga del establecimiento.
   * Genera la **Factura de Venta** para dar cierre contable al ciclo.
3. **Monitoreo Financiero**: Consulta periódicamente el **Panel de Analíticas** y la pestaña **Flujo de Caja** para cerciorarte de que los ingresos proyectados cubren holgadamente los compromisos de compras a proveedores.
