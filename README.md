# Pipeline Docker – Validação Automática do Nginx

**Repositório:** https://github.com/iKazuh/Unidade-9---Desafio-Docker  
**Plataforma de pipeline:** GitHub Actions

## 1. Origem da imagem
A imagem foi obtida do **Docker Hub**, o registry público oficial do Docker:  
https://hub.docker.com/_/nginx

## 2. Imagem escolhida
`nginx:1.27-alpine`: imagem oficial do Nginx sobre Alpine Linux, leve e com tag fixa para garantir reprodutibilidade.

## 3. Para que serve
O Nginx é um servidor web e proxy reverso de alto desempenho. Nesta pipeline, ele serve uma página HTML estática (`site/index.html`).

## 4. Container criado
- **Nome:** `nginx-pipeline-test`
- **Porta:** `8080` (host) → `80` (container)
- **Volume:** `./site` montado em `/usr/share/nginx/html` (somente leitura)

## 5. Comandos Docker utilizados
| Comando | Finalidade |
|---|---|
| `docker --version` | Verifica o Docker no runner |
| `docker pull nginx:1.27-alpine` | Baixa a imagem do registry |
| `docker run -d --name ... -p 8080:80 -v ...` | Cria e executa o container |
| `docker ps` | Confirma que o container está rodando |
| `docker exec ... nginx -v` / `nginx -t` | Executa comandos dentro do container |
| `docker logs` | Exibe os logs do container |
| `docker stop` / `docker rm` | Finaliza e remove o container |

## 6. Como a pipeline valida o serviço
1. **Disponibilidade:** tenta acessar `http://localhost:8080` até 15 vezes, com 2 s de intervalo.
2. **Código HTTP:** verifica com `curl` se a resposta é `200`.
3. **Conteúdo:** verifica se a página contém o texto `Pipeline Docker OK`.
4. **Configuração interna:** roda `nginx -t` dentro do container.

Se alguma validação falhar, o step retorna `exit 1` e a pipeline fica vermelha. A remoção do container acontece sempre (`if: always()`).

## 7. Como executar
- Automaticamente a cada `push` na branch `main`, ou
- Manualmente: aba **Actions** → *Pipeline Docker - Nginx* → **Run workflow**.

## 8. Evidência da execução bem-sucedida
Execução de referência: [Workflow Run #52976957630](https://github.com/iKazuh/Unidade-9---Desafio-Docker/actions/runs/52976957630)

![Pipeline verde](docs/evidencia-pipeline.png)
![Validação HTTP e conteúdo](docs/HTTP_Conteudo.png)
![Operação interna e remoção do container](docs/Docker_Remover.png)

Trecho do log:
```text
Código HTTP recebido: 200
SUCESSO: servidor respondeu 200.
SUCESSO: conteúdo esperado encontrado.
nginx version: nginx/1.27.5
nginx: configuration file /etc/nginx/nginx.conf test is successful
SUCESSO: configuração do Nginx válida.
Container finalizado e removido.
```