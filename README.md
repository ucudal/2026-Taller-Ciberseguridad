# Taller de Ciberseguridad

Material del curso **Taller de Ciberseguridad**, organizado en notebooks de Jupyter. Cada unidad es una guía con conceptos, comandos de ejemplo, referencias y ejercicios.

## Contenido

El índice es [`Taller de Ciberseguridad.ipynb`](./Taller%20de%20Ciberseguridad.ipynb).

| Módulo | Tema | Notebooks |
|---|---|---|
| 1 | Introducción al Ethical Hacking | [`Módulo 1`](./Modulo1/Modulo%201.ipynb) |
| 2 | Metodologías y fases del Ethical Hacking (PTES) | [`Módulo 2`](./Modulo2/Modulo%202.ipynb) |
| 3 | Herramientas esenciales | [`Módulo 3`](./Modulo3/Modulo%203.ipynb), [`Kali Linux`](./Modulo3/kali.ipynb), [`Nmap`](./Modulo3/nmap.ipynb), [`Proxy de ataque`](./Modulo3/proxy.ipynb), [`Metasploit`](./Modulo3/msf.ipynb) |
| 4 | Hacking web y aplicaciones (OWASP Top 10) | [`Módulo 4`](./Modulo4/Modulo%204.ipynb), [`Inyecciones SQL`](./Modulo4/sqli.ipynb), [`XSS`](./Modulo4/xss.ipynb), [`SSRF`](./Modulo4/ssrf.ipynb), [`Command Injection`](./Modulo4/command%20injection.ipynb), [`Path Traversal`](./Modulo4/path%20traversal.ipynb), [`APIs`](./Modulo4/api.ipynb), [`Control de Acceso`](./Modulo4/ac.ipynb) |
| 5 | Hacking de redes y sistemas (HTTP, DNS, SMB) | [`Módulo 5`](./Modulo5/Modulo%205.ipynb), [`HTTP`](./Modulo5/http.ipynb), [`DNS`](./Modulo5/dns.ipynb), [`SMB`](./Modulo5/smb.ipynb) |
| 6 | Trabajo final: Hacker101 CTF y bug bounty | [`Módulo 6`](./Modulo6/Modulo%206.ipynb) |

## Estructura del repositorio

```
.
├── Taller de Ciberseguridad.ipynb   # Índice general del curso
├── Modulo1/                          # Introducción al Ethical Hacking
├── Modulo2/                          # Metodología
├── Modulo3/                          # Herramientas: Kali, Nmap, proxies, Metasploit
├── Modulo4/                          # Hacking web y aplicaciones (OWASP Top 10)
├── Modulo5/                          # Hacking de redes y sistemas (HTTP, DNS, SMB)
├── Modulo6/                          # Trabajo final
```

## Cómo usar el material

Se puede leer directamente en GitHub o en VS Code.

```bash
# Crear y activar un entorno virtual (Python 3.12 o superior)
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Linux / macOS
source .venv/bin/activate

# Instalar dependencias
pip install jupyterlab ipykernel iplantuml plantweb

```


## Evaluación del curso

| Instancia | Modalidad | Peso |
|---|---|---|
| Cuestionarios (2) | Individual, múltiple opción | 20% |
| Entregas de ejercicios prácticos (3) | Individual | 30% |
| Presentación final y trabajo práctico | Individual o grupal: informe de pentest y defensa oral | 30% |

## Referencias principales

Cada módulo posee las referencias del material utilizado para este compendio, así como referencias opcionales para profundizar si así se desea.

## Uso de inteligencia artificial

Se recomienda fuertemente no utilizar inteligencia artificial durante el trascurso de este taller. La experiencia de descubrir una vulnerabilidad utilizando únicamente las habilidades adquiridas es inigualable. No se la pierdan.
En caso de bloqueo extenso (cada uno debe conocer su punto de bloqueo, al no 'tener mas ideas'), las soluciones de los ejercicios pueden ser encontradas en internet en formato texto o video. Se recomienda utilizar estas fuentes de datos en vez de un agente o chat de IA.
