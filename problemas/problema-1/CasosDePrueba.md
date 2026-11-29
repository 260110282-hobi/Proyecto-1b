
# Casos de prueba manuales - Problema 1
## Módulo Financiero 

Se realizaron diez casos de prueba para comprobar el funcionamiento del programa y verificar que los porcentajes de impuesto se apliquen correctamente de acuerdo con las condiciones ingresadas.

### Caso 1. Ambas condiciones verdaderas

**Entradas:**
- Precio base: $10,000
- p = 1 (Sí)
- q = 1 (Sí)

**Cálculo manual:**

Impuesto = 10,000 × 0.00 = $0

Total = 10,000 + 0 = $10,000

**Resultado esperado:**
- Porcentaje: 0%
- Impuesto: $0.00
- Total a pagar: $10,000.00

### Caso 2. Solamente la condición p es verdadera

**Entradas:**
- Precio base: $10,000
- p = 1 (Sí)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 10,000 × 0.08 = $800

Total = 10,000 + 800 = $10,800

**Resultado esperado:**
- Porcentaje: 8%
- Impuesto: $800.00
- Total a pagar: $10,800.00

### Caso 3. Solamente la condición q es verdadera

**Entradas:**
- Precio base: $10,000
- p = 0 (No)
- q = 1 (Sí)

**Cálculo manual:**

Impuesto = 10,000 × 0.08 = $800

Total = 10,000 + 800 = $10,800

**Resultado esperado:**
- Porcentaje: 8%
- Impuesto: $800.00
- Total a pagar: $10,800.00

### Caso 4. Ambas condiciones falsas

**Entradas:**
- Precio base: $10,000
- p = 0 (No)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 10,000 × 0.16 = $1,600

Total = 10,000 + 1,600 = $11,600

**Resultado esperado:**
- Porcentaje: 16%
- Impuesto: $1,600.00
- Total a pagar: $11,600.00

### Caso 5. Equipo de $5,000 con ambas condiciones verdaderas

**Entradas:**
- Precio base: $5,000
- p = 1 (Sí)
- q = 1 (Sí)

**Cálculo manual:**

Impuesto = 5,000 × 0.00 = $0

Total = 5,000 + 0 = $5,000

**Resultado esperado:**
- Porcentaje: 0%
- Impuesto: $0.00
- Total a pagar: $5,000.00

### Caso 6. Equipo de $5,000 con una condición verdadera

**Entradas:**
- Precio base: $5,000
- p = 1 (Sí)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 5,000 × 0.08 = $400

Total = 5,000 + 400 = $5,400

**Resultado esperado:**
- Porcentaje: 8%
- Impuesto: $400.00
- Total a pagar: $5,400.00

### Caso 7. Equipo de $8,500 con una condición verdadera

**Entradas:**
- Precio base: $8,500
- p = 0 (No)
- q = 1 (Sí)

**Cálculo manual:**

Impuesto = 8,500 × 0.08 = $680

Total = 8,500 + 680 = $9,180

**Resultado esperado:**
- Porcentaje: 8%
- Impuesto: $680.00
- Total a pagar: $9,180.00

### Caso 8. Equipo de $8,500 con ambas condiciones falsas

**Entradas:**
- Precio base: $8,500
- p = 0 (No)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 8,500 × 0.16 = $1,360

Total = 8,500 + 1,360 = $9,860

**Resultado esperado:**
- Porcentaje: 16%
- Impuesto: $1,360.00
- Total a pagar: $9,860.00

### Caso 9. Equipo de $12,500 con una condición verdadera

**Entradas:**
- Precio base: $12,500
- p = 1 (Sí)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 12,500 × 0.08 = $1,000

Total = 12,500 + 1,000 = $13,500

**Resultado esperado:**
- Porcentaje: 8%
- Impuesto: $1,000.00
- Total a pagar: $13,500.00

### Caso 10. Equipo de $15,000 con ambas condiciones falsas

**Entradas:**
- Precio base: $15,000
- p = 0 (No)
- q = 0 (No)

**Cálculo manual:**

Impuesto = 15,000 × 0.16 = $2,400

Total = 15,000 + 2,400 = $17,400

**Resultado esperado:**
- Porcentaje: 16%
- Impuesto: $2,400.00
- Total a pagar: $17,400.00

---

## Conclusión de las pruebas

Se plantearon diez casos de prueba utilizando diferentes montos y combinaciones de las condiciones p y q. Los resultados esperados permiten comprobar que el programa aplica correctamente los porcentajes de 0%, 8% y 16%, además de calcular el impuesto y el total a pagar.
