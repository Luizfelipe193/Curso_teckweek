#  Agora é sua vez!

Use este guia rápido para criar sua própria documentação com **Markdown + MkDocs**.

Se esquecer algum comando ou sintaxe durante a atividade, volte aqui para consultar.



---

#  1 — Instalar o MkDocs

No terminal:

pip install mkdocs

pip install mkdocs-material



# criar um novo projeto
mkdocs new meu_projeto

cd meu_projeto


# Estrutura básica do projeto

meu_projeto/
│
├── docs/
│   ├── index.md
│   ├── pagina.md
│   └── imagens/
│
└── mkdocs.yml

# rodar site local
mkdocs serve



# Configuração básica (mkdocs.yml)

site_name: Minha Documentação

nav:
 
 
  - Início: index.md
 
 
  - Página: pagina.md


  




# Sintaxe basica 
  
  (# Título)

(## Subtítulo)

(### Seção)


#Texto

(**negrito**)

(*itálico*)


# Imagens
##Coloque a imagem em:

docs/imagens/logo.png


# Deploy no GitHub Pages

mkdocs gh-deploy

## Seu site ficará disponível em:

https://seu-usuario.github.io/seu-projeto




# Desafio 

## Crie uma página chamada:

meu_projeto.md


E escreva:

sobre você

um projeto

uma tecnologia que gosta

Depois adicione essa página no mkdocs.yml.

