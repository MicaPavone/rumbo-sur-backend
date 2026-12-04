# Rumbo Sur | Diseño de base de datos

**UTN — Backend Developer · Trabajo práctico intermedio**  
**Estudiante:** Micaela Pavone

## 1. Elección del dominio

Rumbo Sur es una aplicación web de turismo que permite a visitantes consultar propuestas de viaje y enviar consultas, y a administradores gestionar la oferta turística y las consultas recibidas.

El diseño continúa el [proyecto React original](https://github.com/MicaPavone/rumbo-sur-react), en particular Destinations.jsx, TravelCard.jsx y Contact.jsx. Usuarios es la entidad obligatoria, viajes la principal, categorías la referenciada y consultas una colección adicional. La autenticación y la gestión administrativa son funcionalidades previstas, no implementadas actualmente.

## 2. Diagrama del modelo

```mermaid
erDiagram
    CATEGORIAS ||--o{ VIAJES : clasifica
    USUARIOS {
        ObjectId _id PK
        String nombre
        String email
        String passwordHash
        String rol
    }
    CATEGORIAS {
        ObjectId _id PK
        String nombre
    }
    VIAJES {
        ObjectId _id PK
        String titulo
        String descripcion
        Number duracionDias
        Number precioDesde
        String moneda
        String imagen
        String alt
        ObjectId categoriaId FK
    }
    CONSULTAS {
        ObjectId _id PK
        String nombre
        String email
        String telefono
        String destino
        String tipoViaje
        String comentarios
        Boolean novedades
        Date fecha
        String estado
    }
```

Cada viaje pertenece a una categoría; una categoría puede clasificar cero o muchos viajes (1:N). `categoriaId` referencia a `categorias._id`. Usuarios y consultas no tienen una referencia obligatoria: el formulario actual admite visitantes sin cuenta y destinos que no están en el catálogo. Los roles controlarán permisos en la futura API, no constituyen una relación de datos.

**Reglas propuestas:** todos los campos son obligatorios salvo comentarios, que admite una cadena vacía. Rol: cliente o admin. Moneda: ARS o USD. Duración: entero positivo; precio: número no negativo. Tipo de viaje: pareja, familia o amigos. Estado: pendiente, respondida o cerrada. Novedades: false por defecto. El destino conserva las opciones del formulario original. La imagen guarda el nombre del recurso existente, que el frontend resolverá. El email de usuario se normalizará a minúsculas. La API validará la existencia de la categoría y evitará eliminar categorías utilizadas.

## 3. Justificación de embeber vs. referenciar

Las categorías se almacenan por separado porque pueden reutilizarse en múltiples viajes. Una referencia ObjectId evita duplicar sus nombres y permite modificarlos en un único documento sin actualizar todos los viajes asociados. También permite gestionar categorías independientemente del catálogo.

Los atributos propios de cada viaje (descripción, precio, moneda, duración e imagen) se guardan directamente en su documento porque se consultan juntos y no necesitan una colección independiente. No se utilizan subdocumentos embebidos en esta versión.

Las consultas conservan los datos de contacto y el destino como valores propios del envío: son una instantánea de lo informado por el visitante, incluso si no tiene cuenta o elige Otro destino. No se fuerza una referencia a un usuario ni a un viaje.

## 4. Índices propuestos

| Colección | Índice | Utilidad |
|---|---|---|
| Todas | `_id` (único, automático) | Identificar cada documento. |
| usuarios | `email` (único) | Evitar cuentas duplicadas y facilitar el inicio de sesión. |
| categorias | `nombre` (único) | Evitar categorías repetidas. |
| viajes | `categoriaId` | Acelerar filtros por categoría. |
| viajes | `moneda`, `precioDesde` (compuesto) | Filtrar y ordenar precios dentro de una misma moneda. |
| consultas | `estado`, `fecha` (compuesto, fecha descendente) | Listar consultas por estado, de más recientes a más antiguas. |

## 5. Documentos de ejemplo

Se utiliza MongoDB Extended JSON: `$oid` representa ObjectId y `$date` representa Date. Los usuarios y consultas son ficticios; los hashes son marcadores ilustrativos, no credenciales válidas. Los viajes y categorías provienen del frontend original.

### usuarios

```json
[
  {
    "_id": {
      "$oid": "000000000000000000000001"
    },
    "nombre": "Ana Pérez",
    "email": "ana@example.com",
    "passwordHash": "HASH_DE_EJEMPLO_NO_UTILIZABLE",
    "rol": "cliente"
  },
  {
    "_id": {
      "$oid": "000000000000000000000002"
    },
    "nombre": "Lucas Díaz",
    "email": "lucas@example.com",
    "passwordHash": "HASH_DE_EJEMPLO_NO_UTILIZABLE",
    "rol": "cliente"
  },
  {
    "_id": {
      "$oid": "000000000000000000000003"
    },
    "nombre": "Sofía Ruiz",
    "email": "sofia@example.com",
    "passwordHash": "HASH_DE_EJEMPLO_NO_UTILIZABLE",
    "rol": "admin"
  }
]
```

### categorias

```json
[
  {
    "_id": {
      "$oid": "00000000000000000000000b"
    },
    "nombre": "Naturaleza"
  },
  {
    "_id": {
      "$oid": "00000000000000000000000c"
    },
    "nombre": "Escapada"
  },
  {
    "_id": {
      "$oid": "00000000000000000000000d"
    },
    "nombre": "Internacional"
  }
]
```

### viajes

```json
[
  {
    "_id": {
      "$oid": "000000000000000000000015"
    },
    "titulo": "Patagonia esencial",
    "descripcion": "7 días entre Bariloche, Villa La Angostura y paisajes que parecen de otro planeta.",
    "duracionDias": 7,
    "precioDesde": 890000,
    "moneda": "ARS",
    "imagen": "card-patagonia.svg",
    "alt": "Ilustración de montañas nevadas y un lago en la Patagonia",
    "categoriaId": {
      "$oid": "00000000000000000000000b"
    }
  },
  {
    "_id": {
      "$oid": "000000000000000000000016"
    },
    "titulo": "Iguazú tropical",
    "descripcion": "4 días de selva, senderos y la fuerza incomparable de las Cataratas del Iguazú.",
    "duracionDias": 4,
    "precioDesde": 520000,
    "moneda": "ARS",
    "imagen": "card-iguazu.svg",
    "alt": "Ilustración de las Cataratas del Iguazú rodeadas de selva",
    "categoriaId": {
      "$oid": "00000000000000000000000c"
    }
  },
  {
    "_id": {
      "$oid": "000000000000000000000017"
    },
    "titulo": "Río de Janeiro",
    "descripcion": "6 días de playa, cultura y paseos clásicos en una de las ciudades más vibrantes de Brasil.",
    "duracionDias": 6,
    "precioDesde": 980,
    "moneda": "USD",
    "imagen": "card-rio.svg",
    "alt": "Ilustración de Río de Janeiro con playa, ciudad y montañas",
    "categoriaId": {
      "$oid": "00000000000000000000000d"
    }
  }
]
```

### consultas

```json
[
  {
    "_id": {
      "$oid": "00000000000000000000001f"
    },
    "nombre": "Ana Pérez",
    "email": "ana@example.com",
    "telefono": "1100000001",
    "destino": "Patagonia",
    "tipoViaje": "familia",
    "comentarios": "Consulta para enero.",
    "novedades": true,
    "fecha": {
      "$date": "2026-12-03T12:00:00Z"
    },
    "estado": "pendiente"
  },
  {
    "_id": {
      "$oid": "000000000000000000000020"
    },
    "nombre": "Lucas Díaz",
    "email": "lucas@example.com",
    "telefono": "1100000002",
    "destino": "Cataratas del Iguazú",
    "tipoViaje": "pareja",
    "comentarios": "Consulta para febrero.",
    "novedades": false,
    "fecha": {
      "$date": "2026-12-03T12:00:00Z"
    },
    "estado": "pendiente"
  },
  {
    "_id": {
      "$oid": "000000000000000000000021"
    },
    "nombre": "María López",
    "email": "maria@example.com",
    "telefono": "1100000003",
    "destino": "Otro destino",
    "tipoViaje": "amigos",
    "comentarios": "Nos interesa Mendoza.",
    "novedades": false,
    "fecha": {
      "$date": "2026-12-03T12:00:00Z"
    },
    "estado": "pendiente"
  }
]
```

