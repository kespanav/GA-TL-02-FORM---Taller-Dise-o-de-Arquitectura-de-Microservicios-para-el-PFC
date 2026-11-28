# GA-TL-02 — Taller de diseño de la arquitectura de microservicios del PFC

Proyecto: **Bolsa de Empleos para Graduados UTEQ**. Asignatura: Aplicaciones Distribuidas (ISR-701), SPA 2026–2027.

Diseño detallado (C4 Nivel 3) que parte de los diagramas C4 Nivel 1 y 2 de la entrega TA-PFC-E1. Se implementará en contenedores en PE-U2 (semana 7) y se completará en TA-PFC-E2 (semana 9).

## Integrantes
| Integrante | Rol | GitHub |
| :--- | :--- | :--- |
| Luis Jeremy Jaramillo Acosta | Arquitecto | `@JeremyJaramillo72` |
| Kenny Isaías España Vera | Líder de Desarrollo | `@kespanav` |
| Heiner Ariel Zambrano Ronquillo | Responsable de Calidad | `@Heiner-ZZZ` |
| Luis Alberto Paca Pilataza | Responsable de Documentación | `@Luis-paca` |

## Contenido
```text
docs/
├── diagramas/
│   ├── c4-nivel3-componentes.drawio   # Diagrama editable (draw.io)
│   ├── c4-nivel3-componentes.png      # Exportación HD
│   └── c4-nivel3-componentes.pdf      # Exportación vectorial
├── adr/                               # ADR-001..002 (E1) y ADR-003..005 (este taller)
├── main.tex / main.pdf                # Tabla de servicios, canales y retroalimentación
├── referencias.bib                    # Referencias IEEE (2021 en adelante)
├── hoja_sga.tex / hoja_sga.pdf        # Hoja de una página para el SGA
└── guia-revision-diseno.md            # Preparación para la revisión de diseño
evidencias/
└── bosquejo/                          # Foto del bosquejo a mano (con fecha visible)
scripts/
└── generar_c4_nivel3.py               # Regenera el .drawio, PNG y PDF del diagrama
```

## Resumen de la arquitectura
- **7 microservicios**, cada uno con su base de datos propia: Identidad y Acceso, Perfiles, Ofertas y Validación, Postulaciones, Ingesta Externa, Notificaciones, y Reportes y Auditoría.
- **API Gateway (Kong OSS)** como entrada única para la SPA web y la app móvil, con enrutamiento, JWT, RBAC y limitación de solicitudes.
- **Canales sincrónicos:** REST/JSON en el borde y gRPC entre servicios.
- **Canales asincrónicos:** RabbitMQ con *outbox* transaccional.

## Regenerar el diagrama
El `.drawio`, el PNG y el PDF salen del mismo modelo para que siempre coincidan. Si se edita el `.drawio` a mano en draw.io, exportar desde ahí (Archivo → Exportar como → PNG/PDF) y **no** volver a ejecutar el script, porque sobrescribe el archivo.
```bash
pip install matplotlib
python scripts/generar_c4_nivel3.py
```

## Compilar los documentos LaTeX
```bash
cd docs
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
pdflatex hoja_sga.tex
```
