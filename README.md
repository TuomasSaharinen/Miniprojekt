# WebDev Provisioner (Miniprojekt)

Idempotentti Ansible-projekti, joka pystyttää Debian-palvelimelle Caddy-web-palvelimen,
UFW-palomuurin ja keskeiset kehitystyökalut yhdellä komennolla.

![Kuva lopputuloksesta](screenshot.png)

- **Tekijät:** Tuomas Saharinen ja Aleksi Siltakoski
- **Lisenssi:** [GNU General Public License v3.0](LICENSE)

---

## Rakenne

Jaettu kolmeen rooliin selkeyden vuoksi.
`devtools` asentaa perustyökalut (git, micro, curl ja htop).
`firewall` aktivoi UFW-palomuurin ja sallii vain SSH-portin 22 ja HTTP-portin 80.
`caddy` asentaa Caddy-web-palvelimen ja luo statussivun.

## Käyttöönotto

Testattu puhtaalla Debian 13 (Trixie) -asennuksella. Asenna vaadittavat ohjelmat,
kloonaa varasto ja aja playbook seuraavilla komennoilla:

```bash
sudo apt-get update && sudo apt-get install -y git ansible
git clone [https://github.com/TuomasSaharinen/Miniprojekt.git](https://github.com/TuomasSaharinen/Miniprojekt.git)
cd Miniprojekt
ansible-playbook -i inventory.ini site.yml -K
```

## Lopputuloksen tarkistus

Avaa selaimessa `http://localhost`

Varmista, että palomuuri on päällä ja sallii portit 80 ja 22:
`sudo ufw status`


## Demo

[Katso demo-video YouTubessa](https://youtu.be/JGaLyO3Kow8)



## Lähteet
- [Ansible Documentation - Roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Caddy Documentation - File Server](https://caddyserver.com/docs/caddyfile/directives/file_server)
- [Debian Wiki - UFW](https://wiki.debian.org/Uncomplicated%20Firewall%20(ufw))
