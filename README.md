# INSM_DSI_6B_2026_Act_08

## 1. Para que sirve el archivo .gitignore?
Es como un filtro de seguridad. Le dice a git que archivos o carpetas no debe seguir ni incluir en el historial. Sirve para mantener el repositorio limpio, evitando que se mezclen archivos innecesarios con el codigo real del proyecto.

## 2. Que tipo de archivos es conveniente ignorar?
Archivos temporales, archivos de configuración local (.env), logs y archivos generados automáticamente.

## 3. Un archivo ignorado se sube a GitHub?
no, si esta en el .gitignore, Git lo ignora por completo. No aparece para hacer el commit y, por lo tanto, nunca llega a subirse a la nube, es la mejor forma de proteger datos sensibles y no llenar GitHub de archivos que no sirven.
