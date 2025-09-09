# Simulador de Compras Sostenibles - Fast prompting

## Introducción

El proyecto busca conectar a los usuarios con productos y emprendimientos sostenibles de Córdoba, facilitando la toma de decisiones de consumo responsable. El objetivo es mostrar cómo las técnicas de **Fast Prompting** pueden optimizar las consultas a la API, mejorando resultados y reduciendo costos.

## Presentación del problema
Los consumidores tienen dificultades para identificar qué productos realmente cumplen criterios de sostenibilidad. Esto genera desinformación, desconfianza y pérdida de tiempo al comparar opciones.  

Resolver este problema es relevante porque:
- Promueve hábitos de consumo responsables.  
- Facilita la experiencia de usuarios interesados en sustentabilidad.  
- Apoya a los pequeños emprendimientos locales.  

## Propuesta de solución
La solución se basa en aplicar **Fast Prompting** para:  
- Generar descripciones claras y concisas de productos.  
- Clasificar productos según criterios sostenibles.  
- Simular un comparador de precios sostenibles.  

Se desarrollará una **POC en Jupyter Notebook** que muestre cómo los prompts optimizados reducen costos de API y mejoran la calidad de las respuestas.

## Justificación de la viabilidad
- **Técnica:** Es viable con Python, OpenAI API y Jupyter Notebook.  
- **Tiempo:** El prototipo puede completarse en pocas semanas.  
- **Recursos:** Solo requiere consultas optimizadas a la API.  
- **Rentabilidad:** Fast Prompting reduce la cantidad de llamadas innecesarias, evitando costos extra.  

## Objetivos
- **General:** Crear un prototipo que muestre cómo Fast Prompting mejora la generación de respuestas en un simulador de productos sostenibles.  
- **Específicos:**  
  - Implementar un notebook demostrativo con ejemplos de prompts.  
  - Comparar resultados entre prompts iniciales y optimizados.  
  - Reducir el número de consultas a la API sin perder calidad.  

## Metodología
1. Seleccionar un caso de uso simple (descripción y clasificación de productos sostenibles).  
2. Probar un prompt base (zero-shot).  
3. Iterar con Fast Prompting: añadir contexto, formato esperado y restricciones de tokens.  
4. Comparar resultados y medir eficiencia.  

## Herramientas y Tecnologías
- Python 3 en Jupyter Notebook.  
- OpenAI API (modelos GPT).  
- Técnicas de prompting: zero-shot, few-shot y fast prompting.  

## Implementación
El proyecto incluye un notebook (`POC_FastPrompting.ipynb`) con ejemplos prácticos. En él se muestra cómo un prompt inicial poco preciso genera respuestas largas y cómo aplicando **Fast Prompting** se obtienen respuestas más claras, breves y eficientes.  
