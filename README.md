# Clube do Relicário — arquivos estáticos v1

Esta pasta contém a interface extraída do tema relicario-v27-clube.xml. O banco, login, tabelas, RPCs, buckets e permissões existentes do Supabase continuam inalterados. Nenhum dado de membros deve ser enviado ao GitHub.

## Publicação gratuita
1. Crie um repositório público `clube-relicario` na conta `relicariodeiris` (ou ajuste o endereço `CLUB_ASSET_BASE` no novo XML).
2. Envie o conteúdo desta pasta para a raiz da branch `main`, incluindo a pasta `v1`, `.nojekyll` e, opcionalmente, `.github/workflows/validar.yml` (validação automática em cada atualização).
3. Em Settings > Pages, escolha Deploy from a branch, `main`, `/ (root)` e Save. Não contrate um plano pago.
4. Antes de instalar o XML, confirme que `https://relicariodeiris.github.io/clube-relicario/v1/clube.js` e `https://relicariodeiris.github.io/clube-relicario/v1/clube.css` abrem e retornam os arquivos. Se o dono ou o nome mudar, ajuste a URL no XML.
5. Faça backup do tema atual no Blogger e instale `relicario-v28-modular.xml`. O XML é fornecido separadamente e NÃO precisa ser publicado no GitHub.
6. Teste o perfil público 001, cadastro, login, logout, recuperação de senha, lista simples, lista elaborada, coleção, resenha com foto, upload e leitura de capa, privacidade e celular. Se falhar, restaure o XML anterior; não altere o Supabase.

## Atualizações
CSS estático em `v1/clube.css`, código em `v1/clube.js`. A lógica ainda é um arquivo único para preservar o escopo e dependências do código legado. A publicação via Pages acontece quando a branch é atualizada. O workflow opcional verifica sintaxe JS e existência do CSS, não executa testes de banco. Se houver mudanças incompatíveis, use nova pasta de versão e atualize `CLUB_ASSET_BASE` no XML. Não publique dados privados, tokens de administrador, segredos, backups ou credenciais no repositório público. A chave publicável Supabase já usada pelo Blogger é própria para o cliente; sua segurança depende das políticas RLS existentes.

## Imagens e backups
Foi preservado o JPEG e o caminho `.jpg` utilizado pelo código legado; a qualidade das novas fotos JPEG processadas por `localImage` foi reduzida adaptativamente. PNG transparente e imagens antigas permanecem intactos. Não há conversão WebP generalizada, pois exigiria revisar o formato, os caminhos e as políticas dos buckets. Faça backup separado do banco e dos arquivos pelo seu ambiente administrativo. Backup automatizado e auditoria de RLS exigem acesso privado e configuração adicional; não armazene backups em repositório público.

## Limites de verificação
A versão é preparada para publicação, mas não está publicada. Não foram realizadas gravações no Supabase. Os testes simulados não substituem os testes no ambiente real.
