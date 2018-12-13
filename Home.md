# Lineamientos de proyectos

## Código fuente

### 1. Separación de Responsabilidades (Principio de Responsabilidad Única)
Separar un problema, clase, método enorme, en secciones más pequeñas para mejorar la mantenibilidad y legibilidad (tanto de la arquitectura, como del código).

Esto también involucra el principio de "Alta Cohesión": Una clase debería tener una única razón para cambiar. Los métodos de una clase que involucran un proceso totalmente distinto a los demás, deben ser separados y relacionados de una manera correcta, es decir, una clase especializada para el propósito que debe cumplir.

Evaluar el nivel de relación que tienen los métodos de una clase o proceso, y si no están muy ligados, deben ser separados.

Fuentes:
https://medium.com/@mpijierro/principios-solid-principio-de-responsabilidad-%C3%BAnica-13eb4d5537c1
https://www.youtube.com/watch?v=bLEnvIBak60&index=3&list=UUs5ccxrTx9k8DN9YXnHm5AQ

### 2. No usar nombres de variables - métodos - clases - columnas de bd con nombres no significativos.
No usar variable "numero1", porque no es descriptivo y dificulta la legibilidad del código, al no dar una idea general o sencilla del propósito que debe cumplir.

### 3. No reutilizar variables.
No usar variable "alto" para luego darle significado de "ancho", para simplemente ahorrar "código". Crear dos variables en la cual cada variable tenga un significad/ propósito único.

### 4. No programar y analizar al mismo tiempo.
Primero analizar, y luego programar.

### 5. No abusar de los comentarios de código.
Demasiados comentarios dejan ver que el código es poco legible en sí mismo. Requiere simplificación, orden, separación, etc.

### 6. Evitar aplicar ingeniería compleja al proyecto, más allá de lo que se requiere.
No implementar funcionalidades pensando que "podrían usarse a futuro" porque esto podría cambiar y este tiempo invertido en hacer una "posible funcionalidad futura" sea desperdiciado.

## Anexos - Referencias
1. Separación de responsabilidades - #1 Programador Senior.
https://www.youtube.com/watch?v=dt5lFypQ4V4&index=4&list=UUs5ccxrTx9k8DN9YXnHm5AQ
2. Cohesión - #2 Programador Senior.
https://www.youtube.com/watch?v=bLEnvIBak60&index=3&list=UUs5ccxrTx9k8DN9YXnHm5AQ
3. Principio KISS - #3 Programador Senior. 
https://www.youtube.com/watch?v=nzWRAKmc3Ng&list=UUs5ccxrTx9k8DN9YXnHm5AQ&index=2
4. Principio YAGNI - #4 Programador Senior
https://www.youtube.com/watch?v=7w6uRN6ecjI&index=1&list=UUs5ccxrTx9k8DN9YXnHm5AQ
