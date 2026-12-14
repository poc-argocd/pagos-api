# Changelog

Editar este archivo (o `VERSION`) y fusionar a `main` genera un release nuevo:
el CI construye una imagen con el SHA del commit y la promueve a dev sola.

## 1.1.0 (commit F)

- Escenario 2 (independencia): nuevo desarrollo que llega a dev mientras E sigue en qa, uat y prod.

## 1.0.5 (commit E)

- Corrección definitiva del bug de C. Es la que se promueve a qa, uat y prod.

## 1.0.4 (commit D)

- QA encontró un bug en C: primer intento de corrección. Llega a dev y no se promueve.

## 1.0.3 (commit C)

- Tercer commit de la iteración. Es el que se promoverá a qa.

## 1.0.2 (commit B)

- Segundo commit de la iteración. Llega a dev y no se promueve.

## 1.0.1 (commit A)

- F7 escenario 1: primer commit de la iteración. Llega a dev y no se promueve.

## 1.0.0

- Primera versión: podinfo 6.17.0 empaquetado como pagos-api.
