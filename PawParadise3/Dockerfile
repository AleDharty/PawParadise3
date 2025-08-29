# Imagen base con Java 17 JRE
FROM eclipse-temurin:17-jre

# Carpeta de trabajo dentro del contenedor
WORKDIR /app

# Copiar el JAR generado por NetBeans (dist/ contiene el jar al hacer Clean and Build)
COPY dist/*.jar app.jar

# Exponer puerto 8080 (Render reasigna con $PORT)
EXPOSE 8080

# Ejecutar el JAR
CMD ["java", "-jar", "app.jar"]
