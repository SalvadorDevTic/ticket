# ADR-002: Servicio de OCR/IA

> **Estado**: ✅ Aprobado  
> **Fecha**: 2024-12-26  
> **Decisores**: Usuario  
> **Decisión**: Ollama + LLaVA (modelo open-source en contenedor Docker)

---

## Contexto

Necesitamos un servicio de OCR (Optical Character Recognition) o IA para extraer automáticamente los campos de las imágenes de tickets/facturas.

### Requisitos:

1. **Precisión** - Reconocer correctamente números, fechas y texto
2. **Velocidad** - Procesamiento en tiempo razonable (< 10s)
3. **Coste** - Considerar volumen de uso esperado
4. **Privacidad** - Datos sensibles de facturas

---

## Opciones

### Opción A: Tesseract.js

**Descripción**: OCR open-source que funciona completamente en el navegador.

| Aspecto | Evaluación |
|---------|------------|
| Precisión | ⭐⭐⭐ Media |
| Velocidad | ⭐⭐⭐ Media (5-15s) |
| Coste | ⭐⭐⭐⭐⭐ Gratis |
| Privacidad | ⭐⭐⭐⭐⭐ 100% local |
| Setup | ⭐⭐⭐⭐ Fácil |

**Pros:**
- Sin costes
- Sin API keys
- Funciona offline
- Datos nunca salen del navegador

**Contras:**
- Menos preciso con tickets complejos
- No entiende contexto (solo extrae texto)
- Requiere post-procesamiento para mapear campos

---

### Opción B: OpenAI Vision API (GPT-4 Vision)

**Descripción**: API de OpenAI que puede analizar imágenes y entender contexto.

| Aspecto | Evaluación |
|---------|------------|
| Precisión | ⭐⭐⭐⭐⭐ Muy alta |
| Velocidad | ⭐⭐⭐⭐ Rápida (2-5s) |
| Coste | ⭐⭐ ~$0.01-0.03/imagen |
| Privacidad | ⭐⭐ Datos enviados a OpenAI |
| Setup | ⭐⭐⭐⭐ Requiere API key |

**Pros:**
- Muy preciso
- Entiende contexto y estructura
- Puede devolver JSON estructurado
- Maneja tickets en mal estado

**Contras:**
- Coste por cada imagen
- Requiere API key
- Datos salen del dispositivo
- Dependencia de servicio externo

---

### Opción C: Google Cloud Vision

**Descripción**: Servicio de Google para análisis de imágenes.

| Aspecto | Evaluación |
|---------|------------|
| Precisión | ⭐⭐⭐⭐ Alta |
| Velocidad | ⭐⭐⭐⭐ Rápida |
| Coste | ⭐⭐⭐ 1000 gratis/mes, luego $1.50/1000 |
| Privacidad | ⭐⭐ Datos enviados a Google |
| Setup | ⭐⭐ Requiere proyecto GCP |

**Pros:**
- Alta precisión
- Tier gratuito generoso
- Bien documentado

**Contras:**
- Configuración de GCP compleja
- Solo extrae texto (no estructura)
- Requiere credenciales de servicio

---

### Opción D: Mock/Simulado

**Descripción**: Simular el OCR con datos de ejemplo para desarrollo.

| Aspecto | Evaluación |
|---------|------------|
| Precisión | N/A |
| Velocidad | ⭐⭐⭐⭐⭐ Instantáneo |
| Coste | ⭐⭐⭐⭐⭐ Gratis |
| Privacidad | ⭐⭐⭐⭐⭐ Local |
| Setup | ⭐⭐⭐⭐⭐ Ninguno |

**Pros:**
- Desarrollo sin dependencias
- Testing predecible
- Sin configuración

**Contras:**
- No funciona con imágenes reales
- Solo para desarrollo

---

## Decisión

> ✅ **Ollama + LLaVA (modelo open-source en contenedor Docker)**

### Razonamiento

1. **Privacidad total** - Los datos nunca salen del servidor/máquina local
2. **Sin costes de API** - Modelo gratuito, solo coste de infraestructura
3. **Sin dependencias externas** - Funciona offline una vez descargado
4. **Multimodal** - LLaVA entiende el contexto de la imagen, no solo OCR
5. **Structured output** - Puede devolver JSON con los campos mapeados
6. **API compatible OpenAI** - Fácil integración con el mismo formato de llamadas
7. **Portable** - Contenedor Docker fácil de desplegar

### Trade-offs aceptados

- ⚠️ **Recursos**: Requiere ~8GB RAM (o GPU para mejor rendimiento)
- ⚠️ **Setup inicial**: Necesita Docker y descargar el modelo (~4GB)
- ⚠️ **Velocidad**: Puede ser más lento que OpenAI sin GPU

### Setup del contenedor

```bash
# Iniciar Ollama
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# Descargar modelo LLaVA
docker exec -it ollama ollama pull llava

# (Opcional) Con GPU NVIDIA
docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

### API Endpoint

```
POST http://localhost:11434/api/generate
```

### Ejemplo de llamada

```typescript
const response = await fetch('http://localhost:11434/api/generate', {
  method: 'POST',
  body: JSON.stringify({
    model: 'llava',
    prompt: 'Extrae amount, currency y date de este ticket en JSON',
    images: [base64Image],
    stream: false
  })
});
```

---

## Estrategia de implementación

1. Implementar **Mock** primero para desarrollo de UI
2. Crear **docker-compose.yml** para levantar Ollama
3. Integrar **LLaVA** para producción
4. Fallback a campos manuales si el servicio no está disponible

---

## Referencias

- [Ollama](https://ollama.ai/)
- [LLaVA Model](https://ollama.ai/library/llava)
- [Ollama Docker Hub](https://hub.docker.com/r/ollama/ollama)
