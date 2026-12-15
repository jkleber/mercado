# Lista de Compras

Aplicação web para organizar uma lista de compras por categorias, acompanhar os itens pendentes ou comprados e acessar a lista pelo computador ou celular. Os dados são armazenados e sincronizados com o Firebase Realtime Database.

## Recursos

- Adicionar, editar e remover produtos, com quantidade e marca opcional.
- Criar, editar, ordenar e excluir categorias; ao excluir uma categoria, é possível remover seus itens ou movê-los para outra.
- Filtrar a lista por **Pendentes**, **Comprados** ou **Todos**.
- Buscar produtos pelo nome ou pela marca, inclusive entre itens pendentes e comprados.
- Marcar produtos como comprados com confirmação.
- Baixar a lista exibida em PDF.
- Usar a interface responsiva em dispositivos móveis e computadores.

## Tecnologias

- HTML, CSS e JavaScript.
- Firebase Authentication e Realtime Database (SDK 8.10.0).
- Bootstrap 5.3.3 e Bootstrap Icons 1.11.1.
- jsPDF 2.5.1 e SortableJS 1.15.0.

As bibliotecas são carregadas por CDN. É necessária uma conexão à internet para carregá-las e acessar o Firebase.

## Arquivos principais

- [`index.html`](./index.html): estrutura da aplicação e carregamento das bibliotecas.
- [`script.js`](./script.js): autenticação, operações da lista e integração com o Firebase.
- [`styles.css`](./styles.css): estilos e comportamento responsivo.

## Configuração do Firebase

Cada instalação precisa de um projeto Firebase próprio:

1. Crie um projeto no [Firebase Console](https://console.firebase.google.com/).
2. Ative **Authentication** com o método **E-mail/senha** e crie a conta que terá acesso à aplicação.
3. Crie um **Realtime Database** e escolha a região apropriada.
4. Atualize o objeto `firebaseConfig` em `script.js` com a configuração da aplicação web do seu projeto.
5. Atualize `AUTHORIZED_EMAIL` em `script.js` para o e-mail da conta permitida.
6. Configure as regras do Realtime Database para permitir acesso somente a usuários autorizados. A verificação de e-mail feita no navegador controla a interface, mas não substitui as regras de segurança do banco.
7. Ao publicar, adicione o domínio do site à lista de domínios autorizados do Firebase Authentication.

Não use regras abertas em produção. A configuração web do Firebase é usada no cliente; a proteção dos dados deve ser feita pelas regras do Realtime Database. Não publique senhas, chaves privadas ou outros segredos.

## Executar localmente

O projeto não possui etapa de build nem dependências npm. Sirva os arquivos com um servidor HTTP estático — por exemplo, com Python instalado:

```bash
python -m http.server 8000
```

Depois, abra <http://localhost:8000> no navegador. Também é possível usar a extensão Live Server do Visual Studio Code.

## Publicar

Publique `index.html`, `script.js` e `styles.css` em qualquer hospedagem de sites estáticos. Antes de disponibilizar a aplicação:

- configure o Firebase conforme as instruções acima;
- confira as regras do Realtime Database;
- autorize o domínio de hospedagem no Firebase Authentication;
- confirme que a hospedagem serve os arquivos por HTTPS.

## Contribuições

Sugestões e correções são bem-vindas. Abra uma issue para discutir mudanças maiores e envie um pull request com uma descrição clara do que foi alterado.
