# SoulTV Ad Test - Google IMA Simple Example

Este proyecto es el ejemplo oficial de Google IMA modificado para probar el ad tag de SoulTV.

## Cambios realizados

1. **Ad Tag URL**: Configurado con el ad tag de SoulTV
   - Ad Unit: `/21849154601,23318234000/Ad.Plus-InPage-Video`
   - `description_url` completo: `https://www.soultv.com.br/`

2. **Content URL forzado**: `adsRequest.contentUrl = 'https://www.soultv.com.br/'`
   - Esto hace que Google Ad Manager vea la solicitud como viniendo de soultv.com.br
   - Permite servir anuncios incluso cuando se despliega en Vercel

## Desplegar en Vercel

### Opción 1: CLI (Recomendado)

```bash
cd /tmp/googleads-ima-html5/simple
vercel deploy
```

### Opción 2: GitHub

1. Sube esta carpeta a un repositorio de GitHub
2. Conecta el repositorio con Vercel
3. Despliega automáticamente

## Qué esperar

### ✅ Si funciona (anuncios se muestran):
- **Resultado**: Verás un anuncio antes del video
- **Conclusión**: El targeting en Google Ad Manager permite `www.soultv.com.br`
- **Acción**: Usa el mismo `contentUrl` en tu app de producción

### ❌ Si NO funciona (error 303, sin anuncios):
- **Resultado**: El video se reproduce sin anuncio
- **Conclusión**: Google Ad Manager necesita configuración adicional:
  1. Verificar line items activos
  2. Verificar creatives aprobados
  3. Revisar targeting de dominios
  4. Verificar fechas de inicio/fin de campañas

## Verificar respuesta

1. Abre DevTools (F12)
2. Ve a Network tab
3. Filtra por `pubads.g.doubleclick.net`
4. Revisa los headers de la respuesta:
   - `google-creative-id: -2` = Sin anuncios
   - `google-creative-id: -1` = Demo/house ad
   - `google-creative-id: [número]` = Anuncio real

## Archivos modificados

- `ads.js`: Ad tag URL y contentUrl configurados
- `vercel.json`: Configuración para deploy estático
