# Rocha Engenharia — site institucional

Site estático (HTML, CSS e JavaScript, sem build e sem dependências) da Rocha Engenharia.
Consultoria aeronáutica, projetos, treinamentos, certificações, renovações de licenças e manuais.

- Empresa: Rocha Engenharia — Edilson Alves Rocha Junior
- CNPJ: 50.088.422/0001-39
- Contato: comercial@rocha.eng.br — +55 (62) 9 8468-9607
- Endereço: Aeródromo Nacional de Aviação — Rodovia GO-070, 192, Km 05, Galpões 192 e 193, Goiânia – GO, 74470-440

## Estrutura

```
index.html          página única (todas as seções)
styles.css          estilos
script.js           menu do celular, cabeçalho ao rolar e ano do rodapé
assets/             logotipos (SVG) e favicon
```

## Testar na sua máquina

```bash
cd rocha.eng.br
python3 -m http.server 8080
# abra http://localhost:8080
```

## Instalar na VPS (Ubuntu/Debian com Nginx)

1. Aponte o DNS de `rocha.eng.br` (e `www.rocha.eng.br`) para o IP da VPS: registro `A`.
2. Instale o servidor web e o certificado:

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx git
```

3. Baixe o site:

```bash
sudo mkdir -p /var/www/rocha.eng.br
sudo chown -R "$USER":"$USER" /var/www/rocha.eng.br
git clone https://github.com/edilsonet/rocha.eng.br.git /var/www/rocha.eng.br
```

4. Crie o site no Nginx:

```bash
sudo tee /etc/nginx/sites-available/rocha.eng.br >/dev/null <<'CONF'
server {
    listen 80;
    listen [::]:80;
    server_name rocha.eng.br www.rocha.eng.br;
    root /var/www/rocha.eng.br;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(css|js|svg|png|jpg|jpeg|webp|ico)$ {
        expires 30d;
        add_header Cache-Control "public";
    }
}
CONF

sudo ln -sf /etc/nginx/sites-available/rocha.eng.br /etc/nginx/sites-enabled/rocha.eng.br
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

5. Ative o HTTPS:

```bash
sudo certbot --nginx -d rocha.eng.br -d www.rocha.eng.br
```

O certificado é renovado automaticamente. Para conferir: `sudo certbot renew --dry-run`.

## Atualizar o site

Depois de qualquer alteração publicada neste repositório:

```bash
cd /var/www/rocha.eng.br
git pull
```

Não é necessário reiniciar o Nginx: os arquivos são servidos direto do diretório.

## Observações

- O site não usa banco de dados, formulário com envio nem build. É só copiar os arquivos.
- Para trocar o e-mail, o telefone ou o endereço, edite o `index.html` e o rodapé.
