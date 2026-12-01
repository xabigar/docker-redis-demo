# Demo en clase: una imagen, dos contenedores (Redis)

Acompaña a las diapositivas «Ejemplos reales de imágenes», «Docker Hub» y «Los comandos básicos».
Duración: unos 10 minutos. Funciona igual en macOS, Linux y Windows (PowerShell o CMD).

**Antes de empezar:** Docker Desktop abierto y en marcha (`docker version` debe mostrar *Client* y *Server*).
Conviene hacer el `docker pull` antes de clase: la imagen pesa unos 50 MB.

**Qué se ve:** de la imagen `redis:8` salen dos contenedores, `cache1` y `cache2`; cada uno guarda sus propios datos.

---

## 1. Descargar la imagen — `docker pull`

```bash
docker pull redis:8
```

Se ve cómo baja la imagen por capas. Es la misma orden que aparece en Docker Hub (hub.docker.com/_/redis).

## 2. Dos contenedores de la misma imagen — `docker run`

```bash
docker run -d --name cache1 redis:8
docker run -d --name cache2 redis:8
```

Cada orden devuelve el identificador largo del contenedor. `-d` lo deja en segundo plano y `--name` le da un nombre.

## 3. Ver qué hay en marcha — `docker ps`

```bash
docker ps
```

Aparecen `cache1` y `cache2`, los dos con la imagen `redis:8` y estado *Up*.

## 4. Lo que escribe el contenedor — `docker logs`

```bash
docker logs cache1
```

La última línea dice `Ready to accept connections tcp`: Redis está listo.

## 5. Entrar en los contenedores — `docker exec`

```bash
docker exec -it cache1 redis-cli SET curso sw
docker exec -it cache1 redis-cli GET curso
docker exec -it cache2 redis-cli GET curso
```

Salida esperada:

```
OK
"sw"
(nil)
```

**Lo importante:** `cache2` no conoce el dato que guardamos en `cache1`. Salen de la misma imagen, pero cada contenedor tiene sus propios datos.

Para curiosear dentro de un contenedor con una terminal:

```bash
docker exec -it cache1 sh
redis-cli PING        # responde PONG
exit
```

## 6. Parar y borrar — `docker stop` y `docker rm`

```bash
docker stop cache1 cache2
docker ps -a
docker rm cache1 cache2
```

`docker ps -a` muestra los dos contenedores parados (*Exited*) antes de borrarlos.

## 7. La imagen sigue ahí — `docker images`

```bash
docker images
```

Los contenedores ya no existen, pero `redis:8` sigue descargada: el siguiente `docker run` arranca al instante.

---

## Para dejarlo todo limpio

```bash
docker rmi redis:8
```

## Si algo falla

| Mensaje | Qué pasa | Solución |
| --- | --- | --- |
| `Cannot connect to the Docker daemon` | Docker Desktop no está en marcha | Abrir Docker Desktop y esperar a que diga *Running* |
| `The container name "/cache1" is already in use` | Quedó un contenedor de una prueba anterior | `docker rm -f cache1 cache2` y repetir |
| `the input device is not a TTY` | Terminal sin modo interactivo (p. ej. Git Bash en Windows) | Quitar `-it` o usar PowerShell |
