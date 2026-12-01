
# Miniprojekt
# WebDev Provisioner (Miniprojekt)

Idempotentti Ansible-projekti, joka pystyttää Debian-palvelimelle Caddy-web-palvelimen,
UFW-palomuurin ja keskeiset kehitystyökalut yhdellä komennolla.

![Kuva lopputuloksesta](screenshot.png)

* **Tekijät:** Tuomas Saharinen ja Aleksi Siltakoski
* **Lisenssi:** [GNU General Public License v3.0](LICENSE)

---

## Käyttöönotto

Testattu puhtaalla Debian 13 (Trixie) -asennuksella. Asenna vaadittavat ohjelmat,
 kloonaa varasto ja aja playbook seuraavilla komennoilla:

```bash
sudo apt-get update && sudo apt-get install -y git ansible
git clone https://github.com/TuomasSaharinen/Miniprojekt.git
cd Miniprojekt
ansible-playbook -i inventory.ini site.yml -K


## Lopputuloksen tarkistus

Avaa selaimessa "http://localhost"
Varmista että palomuuri on päällä ja sallii portit 80 ja 22
"sudo ufw status"

