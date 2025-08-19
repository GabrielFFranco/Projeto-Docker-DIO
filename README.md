# Projeto Docker - Curso WEX da DIO

Este repositório contém um projeto simples desenvolvido como parte do **Curso WEX da DIO (Digital Innovation One)**, com o objetivo de aplicar os conhecimentos sobre **Docker**, **Docker Compose** e **serviços web** com HTML estático.

---

## 💡 Sobre o Curso WEX da DIO

O curso faz parte de uma trilha de aprendizado promovida pela WEX em parceria com a DIO, focada em capacitar profissionais com habilidades práticas em tecnologias modernas. Entre os principais tópicos abordados estão:

- Fundamentos de contêineres
- Imagens e containers com Docker
- Orquestração com Docker Compose
- Servidores web (Apache)
- Deploy de aplicações web simples

---

## 🌐 Projeto HTML

O projeto HTML é bem simples e serve como página de boas-vindas. Ele contém:

- Uma **mensagem de boas-vindas**
- Uma explicação sobre o propósito do projeto
- Um layout responsivo e centralizado
- Uma **imagem de fundo** para tornar a interface mais agradável

O conteúdo HTML está localizado na pasta `website` e será servido por um container Apache via Docker.

---

## 🐳 Docker + Apache

Estamos utilizando uma imagem oficial do **Apache HTTP Server (`httpd`)** para servir o conteúdo estático da página HTML.

### Dockerfile

Não é necessário criar um `Dockerfile` personalizado, pois utilizamos diretamente a imagem oficial do Apache com o conteúdo montado via volume.

---