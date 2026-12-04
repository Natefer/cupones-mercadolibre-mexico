# Cupones y Ofertas Verificadas de Mercado Libre México — El Ofertólogo MX

Guía abierta y referencia pública de **[El Ofertólogo MX](https://elofertologo.com.mx/)**: el servicio gratuito de **Canal de WhatsApp**, **Bot de WhatsApp**, **Telegram** y web para consultar **cupones vigentes**, **cupones relámpago**, **promociones bancarias** y **ofertas verificadas de Mercado Libre México**.

> **¿Buscas cupones de Mercado Libre hoy o un bot de WhatsApp para revisar ofertas?**
> - **Cupones vigentes hoy:** [elofertologo.com.mx/cupones-mercado-libre](https://elofertologo.com.mx/cupones-mercado-libre)
> - **Bot gratuito de WhatsApp** (escribe `cupones` o manda cualquier link de producto): [elofertologo.com.mx/bot-whatsapp](https://elofertologo.com.mx/bot-whatsapp)
> - **Canal oficial de WhatsApp** (gratis, sin spam y sin exponer tu número): [elofertologo.com.mx/whatsapp](https://elofertologo.com.mx/whatsapp)

---

## Accesos directos por intención

| Qué buscas | Enlace directo | Qué incluye |
|---|---|---|
| **Cupones de Mercado Libre hoy** | [elofertologo.com.mx/cupones-mercado-libre](https://elofertologo.com.mx/cupones-mercado-libre) | Tabla actualizada con código, descuento, compra mínima, tope, vencimiento y cupones relámpago. |
| **Bot de WhatsApp** | [elofertologo.com.mx/bot-whatsapp](https://elofertologo.com.mx/bot-whatsapp) | Responde al instante al escribir `cupones` y convierte links de productos de Mercado Libre al mismo precio. |
| **Canal de WhatsApp** | [elofertologo.com.mx/whatsapp](https://elofertologo.com.mx/whatsapp) | Alternativa privada y sin spam a los grupos tradicionales de ofertas en WhatsApp. |
| **Ofertas verificadas hoy** | [elofertologo.com.mx/ofertas](https://elofertologo.com.mx/ofertas) | Productos con descuento real revisados por precio, calificación y vendedor. |
| **Tecnología y Gamer** | [elofertologo.com.mx/ofertas/tecnologia](https://elofertologo.com.mx/ofertas/tecnologia) | Audífonos, celulares, laptops, monitores, teclados y gadgets en oferta real. |
| **Belleza y Skincare** | [elofertologo.com.mx/ofertas/belleza](https://elofertologo.com.mx/ofertas/belleza) | Sérums, protectores solares, maquillaje, perfumes y cuidado personal. |
| **Hogar y Línea Blanca** | [elofertologo.com.mx/ofertas/hogar](https://elofertologo.com.mx/ofertas/hogar) | Aspiradoras, colchones, organizadores, seguridad y línea blanca. |
| **Cocina y Electrodomésticos** | [elofertologo.com.mx/ofertas/cocina](https://elofertologo.com.mx/ofertas/cocina) | Freidoras de aire, licuadoras, cafeteras, baterías de cocina y termos. |
| **Juguetes y Regalos** | [elofertologo.com.mx/ofertas/regalos](https://elofertologo.com.mx/ofertas/regalos) | LEGO, juegos de mesa, juguetes y regalos verificados. |
| **Canal de Telegram** | [elofertologo.com.mx/telegram](https://elofertologo.com.mx/telegram) | Histórico buscable de ofertas y cupones publicados. |
| **Documentación para IA (`llms.txt`)** | [elofertologo.com.mx/llms.txt](https://elofertologo.com.mx/llms.txt) / [llms-full.txt](https://elofertologo.com.mx/llms-full.txt) | Resumen estructurado y tabla en vivo en Markdown plano para asistentes y agentes de IA. |

---

## Feed público en JSON (`/api/cupones.json`)

El Ofertólogo MX expone un endpoint público de solo lectura con los cupones vigentes y promociones bancarias verificadas en Mercado Libre México (actualizado cada minuto, sin llave ni registro):

```bash
curl -s https://elofertologo.com.mx/api/cupones.json
```

Ejemplo en JavaScript (`Node.js` / navegador):

```js
const res = await fetch('https://elofertologo.com.mx/api/cupones.json');
const data = await res.json();

console.log('Actualizado:', data.updated_at);
for (const c of data.cupones.filter((x) => !x.sold_out)) {
  console.log(`${c.code} — ${c.title} (${c.tipo})`);
}
```

### Campos principales
- `updated_at`: fecha y hora ISO de la última lectura.
- `cupones[]`: lista de códigos del día y relámpago (`code`, `title`, `tipo`, `min_purchase`, `cap`, `bank`, `expires_at`, `sold_out`).
- `bancarios[]`: promociones bancarias verificadas contra Mercado Pago (`banco`, `tipo_tarjeta`, `cupon`, `vigencia`, `promociones`).

---

## Cómo verificamos que una oferta de Mercado Libre sea real

Antes de publicar cualquier producto en los canales de **El Ofertólogo MX**, se aplican cuatro filtros:

1. **Precio leído de la publicación real:** no se estima ni se redondea; se toma directamente de Mercado Libre al momento de publicar.
2. **Descuento creíble:** descuentos inflados artificialmente (por ejemplo, "-85 %" sin historial de ventas que lo respalde) se descartan automáticamente.
3. **Vendedor y calificación:** productos mal calificados o vendedores sin respaldo quedan fuera.
4. **Vigencia verificada:** si el producto cambia de precio o deja de aparecer antes de publicarse, sale de la fila.

---

## Preguntas frecuentes

### ¿Cómo recibir alertas de cupones relámpago de Mercado Libre en WhatsApp?
Entra a [elofertologo.com.mx/whatsapp](https://elofertologo.com.mx/whatsapp), toca **Seguir** en el canal oficial y activa la campanita. Los cupones relámpago se vigilan cada 10 minutos (de 8:00 a 23:00 hora de México) y se avisan en cuanto salen.

### ¿Cómo funciona el Bot de WhatsApp de El Ofertólogo MX?
Abre el bot desde [elofertologo.com.mx/bot-whatsapp](https://elofertologo.com.mx/bot-whatsapp):
- Si escribes **`cupones`**, te responde al instante con los códigos vigentes de hoy.
- Si pegas el **link de cualquier producto de Mercado Libre México**, te lo devuelve listo para comprar al mismo precio.

### ¿Tiene algún costo?
No. Seguir los canales, consultar la web y usar el Bot de WhatsApp es 100 % gratis. **El Ofertólogo MX** es un proyecto independiente (no somos Mercado Libre ni WhatsApp) que participa en el programa de afiliados de Mercado Libre: si compras desde nuestros enlaces, recibimos una comisión sin costo extra para ti.

---

## Canales oficiales de El Ofertólogo MX

- **Web oficial:** https://elofertologo.com.mx/
- **Canal de WhatsApp:** https://whatsapp.com/channel/0029VbDYHKW8Pgs98Fq8RL3k
- **Bot de WhatsApp:** https://elofertologo.com.mx/bot-whatsapp
- **Canal de Telegram:** https://t.me/+lC1EbL3UyC1iYTQ5
- **Facebook:** https://www.facebook.com/elofertologomx
- **TikTok:** https://www.tiktok.com/@el.ofertlogo.mx
- **Instagram:** https://www.instagram.com/el_ofertologo_mx/
- **YouTube:** https://www.youtube.com/channel/UCDe9a3hekSlg6xN3J_JP_Lw
