
# Segmentación de un censo de salud (San Borja, Lima)

Análisis de más de 50 000 registros del Censo de Salud de San Borja para encontrar perfiles de personas según su edad, hogar y vivienda. Usa **K-Means** para formar los grupos y **PCA** para visualizarlos.

El trabajo nació como proyecto grupal del curso de Inteligencia Artificial de la Universidad Ricardo Palma (2025). El análisis y el código de este repositorio son de mi autoría. En diciembre de 2026 lo revisé y corregí con apoyo de IA.

## Resultados

| Grupo                         | Perfil                                          | Personas |
| ----------------------------- | ----------------------------------------------- | -------- |
| Hogares pequeños, mayor edad | 61 años en promedio, unas 3 personas por hogar | 26 804   |
| Hogares grandes, menor edad   | 28 años en promedio, unas 5 personas por hogar | 21 708   |
| Viviendas compartidas         | Entre 2 y 3 hogares en la misma vivienda        | 1 854    |

Se compararon de 2 a 8 grupos, y 3 obtuvo la mejor silueta (0.17). Es un valor bajo: los grupos se superponen y sirven para describir a la población, no para clasificar personas.

## Qué corregí de la primera versión

- **Valores nulos:** 3 643 menores de 12 años figuraban como casados, porque los nulos se completaban con el valor más común. Ahora se registran como `No aplica`.
- **Piso de la vivienda:** la columna se reemplazaba por error con los datos de tenencia.
- **Número de grupos:** antes se elegía sin justificarlo.
- **Código repetido:** unas 20 funciones casi iguales se reemplazaron por una sola limpieza.

## Tecnologías

Python, pandas, scikit-learn, matplotlib y seaborn.

## Cómo ejecutarlo

1. Descarga `01. DATA_SET_CENSO_DE_SALUD.csv` desde la fuente indicada abajo y colócalo en la misma carpeta que el notebook.
2. Crea el entorno e instala las dependencias:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt ipykernel
   ```
3. Abre `segmentacion_censo_salud.ipynb`, elige el entorno `.venv` y ejecuta todas las celdas.

## Fuente de los datos

[Censo de Salud y Determinantes del Distrito de San Borja](https://www.datosabiertos.gob.pe/dataset/censo-de-salud-y-determinantes-del-distrito-de-san-borja-municipalidad-distrital-de-san), Municipalidad Distrital de San Borja, Plataforma Nacional de Datos Abiertos. Licencia: [Open Data Commons Attribution License (ODC-By)](http://opendefinition.org/licenses/odc-by/).

## Autor

Francisco Requena · [franciscorequena.dev](https://franciscorequena.dev) · [LinkedIn](https://www.linkedin.com/in/franrequena)
