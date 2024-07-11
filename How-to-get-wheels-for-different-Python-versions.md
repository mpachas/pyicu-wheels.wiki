Get your Docker image, run it and use pyenv to install the desired version. Create a virtualenv with that Python version and do the Wheel stuff as written on the main instructions.

Copy your .whl file out of the Docker Image 

```
with docker cp docker_id:/path/to/cached/whl destination
```