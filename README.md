# 📦 Configuración de Tarifas de Envío para PrestaShop 8.1.2

> Sistema completo de gestión de transportistas con tarifas de Correos e InPost para España

[![PrestaShop](https://img.shields.io/badge/PrestaShop-8.1.2-blue.svg)](https://www.prestashop.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Compatible-orange.svg)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Configuración](#configuración)
- [Tarifas Configuradas](#tarifas-configuradas)
- [Personalización](#personalización)
- [Solución de Problemas](#solución-de-problemas)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

---

## 🎯 Descripción

Este proyecto proporciona scripts SQL para configurar automáticamente transportistas y sus tarifas en PrestaShop 8.1.2, específicamente adaptado para tiendas españolas que necesitan gestionar envíos a diferentes zonas geográficas con múltiples operadores logísticos.

### ¿Qué hace este proyecto?

1. **Crea zonas geográficas españolas**: Península, Baleares, Canarias, Ceuta y Melilla
2. **Configura 52 provincias españolas**: Todas asignadas correctamente a sus zonas
3. **Añade transportistas con tarifas**: Correos (servicio premium) e InPost (económico)
4. **Sistema de rangos de peso**: De 0 a 30 kg en 7 tramos
5. **Detección automática**: El cliente ve solo los transportistas disponibles en su zona

---

## ✨ Características

- ✅ **Instalación automatizada** mediante scripts SQL
- ✅ **5 zonas geográficas** españolas configuradas
- ✅ **52 provincias** españolas con sus códigos ISO
- ✅ **Múltiples transportistas**: Correos, InPost (ampliable)
- ✅ **Precios por peso y zona**: 7 rangos de peso configurables
- ✅ **Compatible con PrestaShop 8.1.2**
- ✅ **Sin necesidad de módulos externos**
- ✅ **Fácilmente personalizable**

---

## 📦 Requisitos

- PrestaShop 8.1.2 o superior
- Acceso a phpMyAdmin o consola MySQL
- Prefijo de tablas: `ps_` (o personalizable)
- Base de datos MySQL/MariaDB

---

## 🚀 Instalación

### Paso 1: Backup

**⚠️ CRÍTICO:** Siempre haz un backup de tu base de datos antes de ejecutar los scripts.

```bash
mysqldump -u usuario -p nombre_base_datos > backup_prestashop_$(date +%Y%m%d).sql
```

### Paso 2: Verificar Prefijo

Verifica el prefijo de tus tablas en `/app/config/parameters.php`:

```php
'database_prefix' => 'ps_',
```

Si tu prefijo es diferente, reemplaza `ps_` en todos los scripts.

### Paso 3: Ejecutar Scripts

Ejecuta los scripts en este orden:

#### 3.1. Crear Transportistas de Correos

```bash
# En phpMyAdmin: SQL > Copiar y pegar el contenido de:
correos_import_v3_FIXED.sql
```

Este script crea:
- 5 transportistas de Correos (Península, Baleares, Canarias, Ceuta/Melilla, Portugal)
- 5 zonas geográficas españolas
- 35 rangos de peso (7 por transportista)
- Todas las tarifas de Correos 2025

#### 3.2. Configurar Provincias

```bash
# En phpMyAdmin: SQL > Copiar y pegar el contenido de:
configurar_provincias_SIMPLE.sql
```

Este script crea:
- 52 provincias españolas
- Asignación automática a zonas
- Configuración del país España

#### 3.3. Añadir InPost (Opcional)

```bash
# En phpMyAdmin: SQL > Copiar y pegar el contenido de:
añadir_inpost.sql
```

Este script añade:
- 2 transportistas InPost (Península, Baleares)
- Precios más económicos (~30% menos que Correos)
- Alternativa económica para los clientes

### Paso 4: Configurar Peso en Productos

**IMPORTANTE:** Los productos deben tener peso configurado.

```sql
-- Opción A: Asignar peso a todos los productos (para pruebas)
UPDATE ps_product SET weight = 0.5 WHERE weight = 0 OR weight IS NULL;

-- Opción B: Manualmente en Back Office
-- Catálogo > Productos > Editar > Pestaña Envío > Campo Peso (en kg)
```

### Paso 5: Limpiar Caché

```sql
TRUNCATE TABLE ps_smarty_cache;
TRUNCATE TABLE ps_smarty_lazy_cache;
```

O desde: **Parámetros Avanzados > Rendimiento > Limpiar caché**

---

## 📁 Estructura del Proyecto

```
prestashop-shipping-config/
├── README.md                              # Este archivo
├── correos_import_v3_FIXED.sql           # Script principal - Transportistas Correos
├── configurar_provincias_SIMPLE.sql      # Configuración de provincias españolas
├── añadir_inpost.sql                     # Transportista InPost (opcional)
├── correos_tarifas_2025.csv              # Tarifas en formato CSV (referencia)
├── INSTRUCCIONES_v2.md                   # Guía detallada de instalación
├── SOLUCION_TRANSPORTISTAS.md            # Solución de problemas comunes
├── GUIA_INPOST.md                        # Guía específica de InPost
└── docs/
    ├── screenshots/                       # Capturas de pantalla
    └── sql-reference/                     # Referencias SQL adicionales
```

---

## ⚙️ Configuración

### Zonas Geográficas Creadas

| Zona | Provincias | Uso |
|------|-----------|-----|
| **España - Península** | 47 provincias | Madrid, Barcelona, Sevilla, etc. |
| **España - Islas Baleares** | 1 provincia | Mallorca, Menorca, Ibiza, Formentera |
| **España - Islas Canarias** | 2 provincias | Tenerife, Gran Canaria, etc. |
| **España - Ceuta y Melilla** | 2 provincias | Ceuta y Melilla |
| **Europe (non-EU)** | Portugal | Asignado a zona 7 existente |
| **Andorra** | Andorra | Mismas tarifas que península |

### Transportistas Configurados

#### Correos PAQ Premium

| Transportista | Zonas | Tiempo Entrega |
|--------------|-------|----------------|
| Correos PAQ Premium - Península | Península, Andorra | 24/48h |
| Correos PAQ Premium - Baleares | Islas Baleares | 48/72h |
| Correos PAQ Premium - Canarias | Islas Canarias | 72/96h |
| Correos PAQ Premium - Ceuta/Melilla | Ceuta y Melilla | 48/72h |
| Correos PAQ Premium - Portugal | Portugal | 48/72h |

#### InPost (Opcional)

| Transportista | Zonas | Tipo Entrega |
|--------------|-------|--------------|
| InPost - Península | Península | Punto de recogida |
| InPost - Baleares | Islas Baleares | Punto de recogida |

---

## 💰 Tarifas Configuradas

### Correos PAQ Premium - Península

| Peso | Tarifa sin IVA | IVA 21% | **PVP (configurado)** |
|------|----------------|---------|----------------------|
| 0-1 kg | 12,30 € | 2,58 € | **14,88 €** |
| 1-5 kg | 15,18 € | 3,19 € | **18,37 €** |
| 5-10 kg | 19,86 € | 4,17 € | **24,03 €** |
| 10-15 kg | 23,64 € | 4,96 € | **28,60 €** |
| 15-20 kg | 28,80 € | 6,05 € | **34,85 €** |
| 20-25 kg | 34,10 € | 7,16 € | **41,26 €** |
| 25-30 kg | 39,25 € | 8,24 € | **47,49 €** |

### Correos PAQ Premium - Baleares

| Peso | PVP |
|------|-----|
| 0-1 kg | 16,59 € |
| 1-5 kg | 23,56 € |
| 5-10 kg | 36,72 € |
| 10-15 kg | 49,31 € |
| 15-20 kg | 62,47 € |
| 20-25 kg | 75,58 € |
| 25-30 kg | 88,85 € |

### Correos PAQ Premium - Canarias

| Peso | PVP (sin IVA) |
|------|---------------|
| 0-1 kg | 24,71 € |
| 1-5 kg | 35,01 € |
| 5-10 kg | 44,17 € |
| 10-15 kg | 57,95 € |
| 15-20 kg | 79,12 € |
| 20-25 kg | 100,92 € |
| 25-30 kg | 123,34 € |

### InPost - Península (Precios de Ejemplo)

| Peso | PVP | Ahorro vs Correos |
|------|-----|-------------------|
| 0-1 kg | 9,90 € | -33% |
| 1-5 kg | 12,90 € | -30% |
| 5-10 kg | 16,90 € | -30% |
| 10-15 kg | 19,90 € | -30% |
| 15-20 kg | 24,90 € | -29% |
| 20-25 kg | 29,90 € | -27% |
| 25-30 kg | 34,90 € | -26% |

---

## 🎨 Personalización

### Cambiar Precios

Para actualizar un precio específico:

```sql
-- Ejemplo: Cambiar precio península 0-1kg a 16.00€
UPDATE ps_delivery d
JOIN ps_carrier c ON c.id_carrier = d.id_carrier
JOIN ps_range_weight rw ON rw.id_range_weight = d.id_range_weight
SET d.price = 16.00
WHERE c.name = 'Correos PAQ Premium - Península'
  AND rw.delimiter1 = 0 
  AND rw.delimiter2 = 1;
```

### Añadir Nuevo Transportista

Usa `añadir_inpost.sql` como plantilla:

1. Copia el archivo
2. Reemplaza "InPost" por el nombre del nuevo transportista
3. Ajusta los precios
4. Ejecuta el script

### Modificar Rangos de Peso

Si necesitas rangos diferentes (ej: 0-2kg, 2-5kg, etc.):

1. Edita la sección `INSERT INTO ps_range_weight`
2. Ajusta los valores de `delimiter1` y `delimiter2`
3. Actualiza los precios en la sección `ps_delivery`

### Añadir Más Zonas

Para crear una nueva zona (ej: Portugal continental):

```sql
-- Crear zona
INSERT INTO ps_zone (name, active) VALUES ('Portugal Continental', 1);
SET @nueva_zona = LAST_INSERT_ID();

-- Crear provincia/estado
INSERT INTO ps_state (id_country, id_zone, name, iso_code, tax_behavior, active)
VALUES (
    (SELECT id_country FROM ps_country WHERE iso_code = 'PT'),
    @nueva_zona,
    'Portugal Continental',
    'PT-CON',
    0,
    1
);

-- Asociar transportista a la nueva zona
INSERT INTO ps_carrier_zone (id_carrier, id_zone)
SELECT id_carrier, @nueva_zona 
FROM ps_carrier 
WHERE name = 'Nombre del Transportista';

-- Configurar precios
INSERT INTO ps_delivery (id_carrier, id_range_weight, id_zone, price)
SELECT 
    c.id_carrier,
    rw.id_range_weight,
    @nueva_zona,
    CASE 
        WHEN rw.delimiter1 = 0 AND rw.delimiter2 = 1 THEN 15.00
        -- ... más rangos
    END
FROM ps_carrier c
CROSS JOIN ps_range_weight rw
WHERE c.name = 'Nombre del Transportista'
  AND rw.id_carrier = c.id_carrier;
```

---

## 🔧 Solución de Problemas

### Los transportistas no aparecen en el checkout

**Causa 1: Productos sin peso**
```sql
-- Verificar
SELECT id_product, name, weight FROM ps_product WHERE weight = 0 OR weight IS NULL LIMIT 10;

-- Solución temporal
UPDATE ps_product SET weight = 0.5 WHERE weight = 0 OR weight IS NULL;
```

**Causa 2: Caché no limpiado**
```sql
TRUNCATE TABLE ps_smarty_cache;
TRUNCATE TABLE ps_smarty_lazy_cache;
```

**Causa 3: Zona no asignada**
```sql
-- Verificar zonas de transportistas
SELECT c.name, z.name 
FROM ps_carrier c
LEFT JOIN ps_carrier_zone cz ON c.id_carrier = cz.id_carrier
LEFT JOIN ps_zone z ON z.id_zone = cz.id_zone
WHERE c.name LIKE '%Correos%' OR c.name LIKE '%InPost%';
```

### Aparece solo un transportista

✅ **Esto es correcto**: El sistema muestra solo el transportista correspondiente a la zona del cliente.

- Cliente en Madrid → Solo ve "Correos Península"
- Cliente en Mallorca → Solo ve "Correos Baleares"
- Cliente en Tenerife → Solo ve "Correos Canarias"

### Precios incorrectos

**Verificar precios configurados:**
```sql
SELECT 
    c.name as Transportista,
    z.name as Zona,
    CONCAT(rw.delimiter1, '-', rw.delimiter2, ' kg') as Rango,
    d.price as Precio
FROM ps_delivery d
JOIN ps_carrier c ON c.id_carrier = d.id_carrier
JOIN ps_zone z ON z.id_zone = d.id_zone
JOIN ps_range_weight rw ON rw.id_range_weight = d.id_range_weight
WHERE c.name LIKE '%Correos%' OR c.name LIKE '%InPost%'
ORDER BY c.name, z.name, rw.delimiter1;
```

### Error: No se reconoce la columna 'delay'

Si tu PrestaShop tiene una estructura diferente:

```sql
-- Verificar estructura
SHOW COLUMNS FROM ps_carrier;

-- El campo delay debe estar en ps_carrier_lang, no en ps_carrier
```

Usa el script `correos_import_v3_FIXED.sql` que ya tiene esto corregido.

### Provincias no aparecen en el formulario

```sql
-- Verificar que España tiene estados habilitados
UPDATE ps_country 
SET contains_states = 1,
    need_zip_code = 1
WHERE iso_code = 'ES';
```

---

## 📊 Consultas Útiles

### Ver todos los transportistas activos

```sql
SELECT id_carrier, name, active, deleted, max_weight
FROM ps_carrier
WHERE deleted = 0
ORDER BY position;
```

### Ver zonas y sus provincias

```sql
SELECT 
    z.name as Zona,
    COUNT(s.id_state) as 'Nº Provincias',
    GROUP_CONCAT(s.name ORDER BY s.name SEPARATOR ', ') as Provincias
FROM ps_zone z
LEFT JOIN ps_state s ON s.id_zone = z.id_zone
WHERE z.name LIKE '%España%' OR z.name = 'Andorra'
GROUP BY z.id_zone, z.name;
```

### Ver precios de un transportista

```sql
SELECT 
    z.name as Zona,
    CONCAT(rw.delimiter1, '-', rw.delimiter2, ' kg') as Peso,
    CONCAT(d.price, ' €') as Precio
FROM ps_carrier c
JOIN ps_carrier_zone cz ON c.id_carrier = cz.id_carrier
JOIN ps_zone z ON z.id_zone = cz.id_zone
JOIN ps_range_weight rw ON rw.id_carrier = c.id_carrier
JOIN ps_delivery d ON d.id_carrier = c.id_carrier 
    AND d.id_zone = z.id_zone 
    AND d.id_range_weight = rw.id_range_weight
WHERE c.name = 'Correos PAQ Premium - Península'
ORDER BY z.name, rw.delimiter1;
```

### Comparar precios entre transportistas

```sql
SELECT 
    c.name as Transportista,
    CONCAT(rw.delimiter1, '-', rw.delimiter2, ' kg') as Rango,
    MIN(d.price) as 'Precio mínimo',
    MAX(d.price) as 'Precio máximo'
FROM ps_carrier c
JOIN ps_range_weight rw ON rw.id_carrier = c.id_carrier
JOIN ps_delivery d ON d.id_range_weight = rw.id_range_weight 
    AND d.id_carrier = c.id_carrier
WHERE c.name LIKE '%Península%'
GROUP BY c.name, rw.delimiter1, rw.delimiter2
ORDER BY rw.delimiter1;
```

---

## 🎯 Casos de Uso

### E-commerce Multi-zona

Si vendes a toda España y necesitas:
- ✅ Tarifas diferentes por zona geográfica
- ✅ Múltiples opciones de envío
- ✅ Detección automática de zona del cliente
- ✅ Sistema escalable

### Tienda con Productos Pesados

Si vendes productos de diferentes pesos:
- ✅ 7 rangos de peso configurados (0-30 kg)
- ✅ Precios proporcionales al peso
- ✅ Fácil añadir más rangos

### Estrategia de Precios Competitiva

Si quieres ofrecer opciones económicas:
- ✅ Correos como opción premium
- ✅ InPost como opción económica
- ✅ Cliente elige según necesidad/presupuesto

---

## 🚢 Roadmap

### Versión Actual (v1.0)
- [x] Transportistas Correos configurados
- [x] Provincias españolas
- [x] InPost como alternativa económica
- [x] Documentación completa

### Futuras Mejoras (v2.0)
- [ ] Módulo PHP para gestión visual
- [ ] Importación CSV de tarifas
- [ ] Calculadora de margen de beneficio
- [ ] Soporte para envío gratis condicional
- [ ] Integración con APIs de tracking
- [ ] Multi-idioma en descripciones

### En Consideración
- [ ] Soporte para más transportistas (SEUR, MRW, GLS, DHL)
- [ ] Tarifas por código postal específico
- [ ] Descuentos por volumen
- [ ] Embalajes con coste adicional

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Si quieres mejorar este proyecto:

1. **Fork** el repositorio
2. Crea una **rama** para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. Abre un **Pull Request**

### Ideas para contribuir:
- 📝 Mejorar la documentación
- 🐛 Reportar bugs
- ✨ Añadir nuevos transportistas
- 🌍 Traducir a otros idiomas
- 🔧 Optimizar consultas SQL
- 📊 Añadir más casos de uso

---

## 📝 Changelog

### [1.0.0] - 2025-11-02

#### Añadido
- Script inicial de creación de transportistas Correos
- Configuración de 52 provincias españolas
- Script para añadir InPost como alternativa
- Documentación completa en español
- Guías de solución de problemas
- Consultas SQL de diagnóstico

#### Corregido
- Compatibilidad con estructura de PrestaShop 8.1.2
- Campo `delay` movido a `ps_carrier_lang`
- Eliminación de dependencias innecesarias

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2025 [Tu Nombre/Organización]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 👤 Autor

**Tu Nombre**
- GitHub: [@tuusuario](https://github.com/tuusuario)
- Email: tuemail@example.com

---

## 🙏 Agradecimientos

- [PrestaShop](https://www.prestashop.com/) - E-commerce platform
- [Correos](https://www.correos.es/) - Tarifas oficiales 2025
- Comunidad de PrestaShop España

---

## 📚 Recursos Adicionales

### Documentación Oficial
- [PrestaShop Developer Docs](https://devdocs.prestashop.com/)
- [PrestaShop Database Schema](https://devdocs.prestashop.com/8/development/database/)

### Guías Relacionadas
- [Cómo configurar transportistas en PrestaShop](https://www.prestashop.com/es/blog/guia-transportistas)
- [Gestión de zonas y países](https://www.prestashop.com/es/blog/zonas-geograficas)

### Tarifas Oficiales
- [Correos - Tarifas PAQ Premium 2025](https://www.correos.es/es/es/empresas/enviar/paqueteria-nacional/paq-premium)
- [InPost España](https://inpost.es/)

---

## ⭐ Si te ha sido útil...

Si este proyecto te ha ayudado, considera:
- Darle una ⭐ en GitHub
- Compartirlo con otros desarrolladores PrestaShop
- Contribuir con mejoras
- Reportar issues o sugerencias

---

## 📞 Soporte

¿Necesitas ayuda?

1. **Issues**: [Reportar un problema](https://github.com/tuusuario/prestashop-shipping-config/issues)
2. **Discussions**: [Hacer una pregunta](https://github.com/tuusuario/prestashop-shipping-config/discussions)
3. **Email**: tuemail@example.com

---

**Hecho con ❤️ para la comunidad PrestaShop en España** 🇪🇸

---

*Última actualización: 2 de noviembre de 2025*

###
Con la ayuda de Claude.ai
https://claude.ai/share/77d9033a-4edf-4686-a5cc-b6dc1c91610b
