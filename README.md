# Komainu

Sistema de detección de intrusos (IDS) para Linux, escrito en Rust y basado en eBPF/XDP.

Trabajo de Fin de Grado de Ingeniería Informática, Universidad de Alicante (curso 2026-27).

## Qué hará

- Analizar el tráfico entrante desde el kernel con XDP.
- Detectar inundaciones SYN, UDP e ICMP, escaneos de puertos e IPs en lista negra.
- Guardar alertas y estadísticas en SQLite.
- Exportar los datos a Elasticsearch y Kibana (opcional).
- Bloquear tráfico malicioso con `XDP_DROP` (después de la detección).

## Requisitos

- Rust estable
- Linux con kernel 5.8 o superior (para la parte de eBPF/XDP)

## Uso

```bash
git clone https://github.com/Mej32/komainu.git
cd komainu
cargo run
```

## Autor

Jesús Ballesteros Navarro