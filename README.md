# Patrones de Diseño Agéntico

## Aprendiendo sobre patrones de diseño para agentes

Este es el repositorio del proyecto para aprender sobre patrones de diseño para agentes.

### Tecnologías

- TypeScript
- Node.js
- [AI SDK](https://www.npmjs.com/package/ai)
- [Zod](https://www.npmjs.com/package/zod)

### Levantar proyecto

1. Clonar el `.env.template` y renombrarlo a `.env`
2. Llenar las variables de entorno
3. Instalar las dependencias `pnpm install`
4. Ejecutar el proyecto `pnpm dev`
5. Cambiar el `main.ts` para ejecutar el patrón que se desee

## Actualizar dependencias (Opcional)

Para actualizar todas las dependencias a las últimas versiones permitidas por package.json, ejecuta:

```bash
pnpm update
```

Si quieres actualizar una dependencia específica a la última versión (mayor, menor, o patch), usa:

```bash
pnpm add nombre-del-paquete@latest
```

Para revisar si hay actualizaciones disponibles y ver sugerencias:

```bash
pnpm outdated
```

**Nota:** Si quieres actualizar todas las dependencias a la última versión disponible (rompiendo potencialmente cambios mayores), puedes usar herramientas como [`npm-check-updates`](https://www.npmjs.com/package/npm-check-updates):

```bash
pnpm dlx npm-check-updates -u
pnpm install
```

Esto modificará tu `package.json` con las versiones más recientes.

### Precargar los modelos sin hacer consultas

```
Opcional: precargar gemma4:12b en VRAM sin hacer una pregunta

Como el servicio tiene OLLAMA_MAX_LOADED_MODELS=1 y OLLAMA_KEEP_ALIVE=10m, el modelo se carga automáticamente en la primera petición y se descarga tras 10 minutos inactivo. Si quieres dejarlo precargado en memoria antes de enviar consultas:

  curl -s http://127.0.0.1:11434/api/generate -d '{
    "model": "gemma4:12b",
    "keep_alive": "10m"
  }'
```

### Verificación y descarga de VRAM

ollama ps # confirma que gemma4:12b está cargado (100% GPU)
ollama-agent unload # libera VRAM sin detener el servicio (o: ollama stop gemma4:12b)
sudo systemctl stop ollama # detiene el servicio por completo3. Verificación y descarga de VRAM

    ollama ps                  # confirma que gemma4:12b está cargado (100% GPU)
    ollama-agent unload        # libera VRAM sin detener el servicio (o: ollama stop gemma4:12b)
    sudo systemctl stop ollama # detiene el servicio por completo

commit de testing
