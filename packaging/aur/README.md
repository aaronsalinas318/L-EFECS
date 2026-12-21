# Paquete AUR de L-EFCS

`l-efcs-git` empaqueta la rama `master` del repositorio
(<https://github.com/aaronsalinas318/L-EFECS>). Es la variante adecuada mientras
no exista un tag de versión estable.

## Instalar localmente (probarlo)

```sh
cd packaging/aur/l-efcs-git
makepkg -si
```

`makepkg` descarga el código desde GitHub, compila con `cargo` y instala el
binario, el icono y el lanzador `.desktop`.

## Publicar en AUR

1. Creá la cuenta en <https://aur.archlinux.org> y subí tu clave SSH pública.
2. Cloná el repositorio vacío del paquete:

   ```sh
   git clone ssh://aur@aur.archlinux.org/l-efcs-git.git
   ```

3. Copiá `PKGBUILD` y `.SRCINFO` a ese directorio.
4. Regenerá `.SRCINFO` si tocás el `PKGBUILD`:

   ```sh
   makepkg --printsrcinfo > .SRCINFO
   ```

5. Hacé commit y push:

   ```sh
   git add PKGBUILD .SRCINFO
   git commit -m "Add l-efcs-git"
   git push
   ```

Después cualquiera lo instala con un helper:

```sh
yay -S l-efcs-git
# o
paru -S l-efcs-git
```

## Paquete estable

Cuando etiquetes una versión (`git tag v0.1.0 && git push --tags`), conviene
publicar además `l-efcs` usando el tarball del tag y un `sha256sum` fijo en vez
de `SKIP`.
