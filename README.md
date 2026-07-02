# TaskManager - Compose & Room

Aplicación Android de gestión de tareas desarrollada con Jetpack Compose y Room Database.

## Autores

- Jeremy Martinez
- Octavio Frauca

## Descripción

Aplicación que permite registrar, visualizar, actualizar y eliminar tareas, así como marcarlas como completadas, utilizando almacenamiento local con Room.

## Tecnologías

- Kotlin
- Jetpack Compose
- Room Database
- ViewModel
- StateFlow

## Arquitectura

El proyecto sigue una arquitectura por capas:

- **data**: `Task` (Entity), `TaskDao`, `AppDatabase`, `TaskRepository`
- **viewmodel**: `TaskViewModel`
- **ui**: `TaskListScreen` (interfaz en Compose)

## Cómo correrlo

1. Clonar el repositorio.
2. Abrir la carpeta del proyecto en Android Studio.
3. Esperar la sincronización de Gradle.
4. Ejecutar en un emulador o dispositivo físico (Run ▶).
