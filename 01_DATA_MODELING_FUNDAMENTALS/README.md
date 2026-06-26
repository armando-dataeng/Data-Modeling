# DATA MODELING FUNDAMENTALS

## Definición

El Data Modeling (Modelado de Datos) es el proceso de identificar, organizar y representar la información de un negocio para diseñar una estructura de datos clara, consistente y preparada para ser implementada en una base de datos.

Su objetivo es transformar los requerimientos del negocio en un modelo que pueda ser comprendido tanto por usuarios de negocio como por desarrolladores, arquitectos y administradores de bases de datos.

---

# ¿Por qué existe?

Toda organización genera información.

Por ejemplo, un banco necesita almacenar datos sobre:

```text
Clientes

Cuentas

Transacciones

Tarjetas

Préstamos

Empleados

Sucursales
```

---

Pregunta:

```text
¿Cómo organizamos

toda esta información

para que sea fácil

de almacenar

y consultar?
```

---

La respuesta es:

```text
Data Modeling.
```

---

# Concepto Fundamental

El Modelado de Datos consiste en representar la realidad mediante estructuras organizadas.

Su objetivo es responder preguntas como:

```text
¿Qué información existe?

↓

¿Cómo se relaciona?

↓

¿Cómo se almacenará?

↓

¿Cómo podrá consultarse?
```

---

# Arquitectura del Modelado

Todo proceso de modelado sigue una evolución.

```text
Business Requirements

        │

        ▼

Conceptual Model

        │

        ▼

Logical Model

        │

        ▼

Physical Model

        │

        ▼

Database
```

---

Cada etapa agrega un mayor nivel de detalle.

---

# Ejemplo de Negocio

Supongamos el siguiente requerimiento:

```text
Un banco necesita administrar
clientes y las cuentas
que pertenecen a cada cliente.
```

---

Todavía NO pensamos en SQL.

Primero entendemos el negocio.

---

# Modelo Conceptual

Identificamos únicamente los conceptos principales.

```text
Cliente

Cuenta
```

---

Todavía no existen:

- Tablas
- Columnas
- Tipos de datos
- Claves

Solo hablamos del negocio.

---

# Modelo Conceptual (Diagrama)

```text
+-----------+
|  Cliente  |
+-----------+
       │
       │ posee
       │
+-----------+
|  Cuenta   |
+-----------+
```

---

# Modelo Lógico

Ahora agregamos información.

```text
CLIENTE

ClienteID

Nombre

Correo

-----------------------

CUENTA

CuentaID

NumeroCuenta

Saldo

ClienteID
```

---

Aquí ya aparecen atributos y relaciones.

---

# Modelo Físico

Finalmente implementamos el modelo en una base de datos.

```sql
CREATE TABLE Customers
(
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100)
);

CREATE TABLE Accounts
(
    AccountID INT PRIMARY KEY,
    AccountNumber VARCHAR(20),
    Balance DECIMAL(18,2),
    CustomerID INT REFERENCES Customers(CustomerID)
);
```

---

Ahora el modelo ya puede utilizarse por una aplicación.

---

# Evolución Completa

```text
Necesidad del negocio

        │

        ▼

Cliente posee cuentas

        │

        ▼

Modelo Conceptual

        │

        ▼

Modelo Lógico

        │

        ▼

Modelo Físico

        │

        ▼

SQL
```

---

# ¿Quién utiliza Data Modeling?

El Modelado de Datos es utilizado por:

```text
Database Designers

Database Administrators

Data Engineers

Data Architects

Backend Developers

Business Analysts
```

---

# Beneficios

## Organización

Representa claramente la información.

---

## Comunicación

Facilita el entendimiento entre negocio y tecnología.

---

## Calidad

Reduce errores de diseño.

---

## Escalabilidad

Permite que la base de datos crezca correctamente.

---

## Mantenimiento

Hace que el sistema sea más fácil de modificar.

---

# Caso Real

Una institución financiera necesita desarrollar un nuevo sistema bancario.

Antes de escribir una sola línea de SQL, el equipo diseña un modelo que representa:

- Clientes
- Cuentas
- Tarjetas
- Transacciones
- Préstamos
- Sucursales

Gracias a este modelo, todos los equipos comparten una misma visión de la información antes de comenzar el desarrollo.

---

# Buenas Prácticas

## Comprender primero el negocio

No diseñar tablas sin conocer los procesos.

---

## Utilizar nombres claros

Las entidades deben representar conceptos del negocio.

---

## Evitar complejidad innecesaria

Comenzar con modelos simples.

---

## Validar el modelo

Revisarlo junto con los usuarios del negocio.

---

## Documentar

Todo modelo debe estar acompañado de documentación.

---

# Error Común

Comenzar creando tablas directamente.

```text
SQL

↓

Sin comprender

el negocio.
```

---

Resultado:

```text
Modelo difícil

de mantener.
```

---

# Error Conceptual Frecuente

Muchos creen:

```text
Data Modeling

=

Crear tablas.
```

---

Incorrecto.

El Modelado de Datos comienza mucho antes.

Primero se comprende:

```text
El negocio.
```

Después:

```text
Los datos.
```

Y finalmente:

```text
La implementación.
```

---

# Caso de Entrevista

## Pregunta

```text
¿Qué es el Data Modeling
y cuál es su objetivo?
```

---

## Respuesta

```text
El Data Modeling es el proceso de representar la información de un negocio mediante modelos conceptuales, lógicos y físicos, con el objetivo de diseñar una base de datos organizada, consistente y preparada para soportar las necesidades de una aplicación.
```

---

# Pensamiento de un Data Modeler

Antes de comenzar un modelo pregúntate:

1. ¿Qué problema del negocio estoy resolviendo?
2. ¿Qué información necesita almacenarse?
3. ¿Qué entidades existen?
4. ¿Cómo se relacionan?
5. ¿Cómo crecerá el sistema en el futuro?
6. ¿El modelo es fácil de entender?
7. ¿Puede implementarse correctamente en una base de datos?

---

# Relación con los siguientes módulos

```text
DATA MODELING FUNDAMENTALS
            ↓
ENTITIES AND ATTRIBUTES
            ↓
RELATIONSHIPS
            ↓
CARDINALITY
            ↓
OPTIONALITY
```

---

# Resumen

El Data Modeling es el proceso de transformar los requerimientos de un negocio en modelos que representan la información de forma estructurada y organizada.

Conceptos principales:

- Requerimientos de negocio.
- Modelo Conceptual.
- Modelo Lógico.
- Modelo Físico.
- Implementación en SQL.

El Modelado de Datos constituye la base sobre la cual se construyen aplicaciones, bases de datos, Data Warehouses y plataformas modernas de Ingeniería de Datos.
