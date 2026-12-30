<div align="center">

<img src="misc/logo2.svg" width="400"/>
</div>

## Hiya!

***Lychee*** is a [boot**c**](https://bootc.dev) Linux image focusing on stability and reliability with sensibly configured, [sandboxed](https://flatpak.org/) applications, as well as some accessibility tweaks.

It uses the [niri](https://github.com/niri-wm/niri) scrolling window manager with [noctalia](https://noctalia.dev/shell)'s shell, configured to be as space- and resource-efficient as possible. Unnecessary borders, rounded corners and flashy animations are removed and in lieu of square windows, a compact sidebar, and a desktop that runs on four gigabytes of memory.

<br>

[<img src="misc/screenshot.png"/>](interface.md)

<br>

## Installation

### Rebasing

You can [rebase](https://docs.fedoraproject.org/en-US/atomic-desktops/updates-upgrades-rollbacks/#rebasing) to ***Lychee*** from any existing [boot**c**](https://bootc.dev)/[RPM-OSTree](https://coreos.github.io/rpm-ostree) system. Your data in `/home`, including Flatpak apps, persist across deployments.

`bootc switch --apply ghcr.io/calamityfox/lychee:latest`

> The first rebase is not verified since my Cosign key isn't installed yet, but all future upgrades are automatically verified against [`/usr/share/lychee/cosign.pub`](root/usr/share/lychee/cosign.pub)

<br>

### Fallback: rebasing with OSTree

If you with to be able to [pin your current deployment](https://docs.fedoraproject.org/en-US/atomic-desktops/updates-upgrades-rollbacks/#pinning-and-cleaning-deployments), or want to [layer packages](https://docs.fedoraproject.org/en-US/iot/adding-layered), you can rebase with RPM-OSTree directly. However, it's possible that [boot**c** will replace OSTree entirely](https://discussion.fedoraproject.org/t/why-replace-ostree-with-bootc-doesnt-ostree-do-its-job-well/147103/3) at some point.
```
sudo ostree admin pin 0
rpm-ostree rebase --reboot ostree-unverified-registry:ghcr.io/calamityfox/lychee:latest

# Optional: rebase again to signed image after booting from unsigned:
rpm-ostree rebase ostree-image-signed:docker://ghcr.io/calamityfox/lychee:latest
```
> Unlike with boot**c**, OSTree doesn't automatically follow [`/etc/containers/policy.json`](root/etc/containers/policy.json) so you have to manually rebase to the signed image, after which all updates are verified.

<br>

### ISO builds

Full ISO builds will come at some point, but I'm focusing on making ***Lychee*** actually work. Follow [#6](https://github.com/CalamityFox/Lychee/issues/6) for updates.

<br>


## Development

### Bug reporting

If you find any bugs or issues in ***Lychee***, please [report them!](https://github.com/CalamityFox/Lychee/issues) If you don't want to share the issue publicly you can also send me an email, and encrypt your message with my [age](https://github.com/FiloSottile/age) [`public key`](misc/age.pub):

*calamityfox [at] purelymail [dot] com*

<br>

### [`run.yml`](.github/workflows/run.yml) workflow

***Lychee*** pulls [fedora-bootc:latest](quay.io/fedora/fedora-bootc) and builds it with [Buildah](https://buildah.io/) using the `lycheemake`. It's then rechunked with [Chunkah](https://github.com/coreos/chunkah) and pushed to GitHub's [Container Registry](https://github.blog/news-insights/product-news/introducing-github-container-registry), and signed with my [Cosign](https://github.com/sigstore/cosign) [`public key`](misc/cosign.pub) to verify the authenticity of the uploaded image.

<br>

### [`tag.yml`](.github/workflows/tag.yml) workflow

Changes to ***Lychee*** are pushed to `lychee:unstable`, where I test them to ensure nothing is broken. If a commit is stable, I promote it to `lychee:latest` and users can update to it.

<br>

<div align="center">

[<img src="misc/footer.svg" width="350"/>](noai.md)
</div>

