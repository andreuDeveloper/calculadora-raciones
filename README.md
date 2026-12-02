# Calculadora de raciones

Calculadora para repartir comida ya cocinada en raciones, según lo que cada uno pesó en crudo.

**Úsala aquí:** https://andreudeveloper.github.io/calculadora-raciones/

1. Pones el alimento base (pasta, arroz, patata…) y los gramos en crudo de cada ración (mínimo 2).
2. Pesas el alimento cocinado y los extras (sofrito, verdura, salsa…).
3. Te dice cuánto poner en cada plato, con el desglose de base y extras, y la lectura de báscula si apuntas lo que pesa el plato vacío.

Es una sola página estática, sin servidor. Los datos se guardan en el propio móvil y se puede instalar en la pantalla de inicio.

El botón **Compartir enlace** genera una URL con todos los datos (`?d=…`) para que otra persona abra la calculadora ya rellena.

## Publicar en GitHub Pages

Settings → Pages → Deploy from a branch → `main` / `(root)`.
