# Sistema de Ponto

Protótipo de ponto eletrônico em React que registra a batida com localização GPS e dados técnicos do aparelho, com painel separado para colaborador e administrador.

## Sobre o projeto

A proposta é registrar o ponto pelo navegador e guardar, junto com o horário, evidências de onde e de que aparelho a batida foi feita. O colaborador bate o ponto, envia justificativas e anexa atestados; o administrador vê todos os registros, confere os detalhes de cada um, corrige horários com motivo registrado e imprime um relatório.

É um projeto de demonstração que roda só no navegador: não há back-end, os usuários de teste estão definidos no código e os registros ficam no `localStorage`.

## Funcionalidades

### Colaborador

- Relógio em tempo real e botão de registro de ponto.
- Captura de latitude, longitude, precisão e velocidade pela Geolocation API.
- Coleta de dados técnicos: user agent, plataforma, idioma, tipo de dispositivo, resolução da tela, toque, memória e núcleos de CPU (quando o navegador informa), bateria (Battery API) e IP, provedor, cidade e estado (consulta ao ipapi.co).
- Intervalo de 60 segundos entre registros para evitar batidas duplicadas.
- Justificativa de ponto com data, hora e motivo (registro manual, fica como pendente).
- Envio de atestado ou documento (imagem ou PDF, até 500 KB, salvo em base64).
- Histórico pessoal com detalhes de cada registro e link para o Google Maps.
- Notificações visuais (toast) para cada ação.

### Administrador

- Indicadores: total de registros, registros com GPS, registros manuais e registros editados.
- Tabela com todos os registros e busca por nome ou usuário.
- Detalhe completo de cada registro: localização, rede, dispositivo, bateria e tela, com opção de ver os dados brutos.
- Visualização dos anexos enviados.
- Edição do horário de um registro com motivo obrigatório; o registro fica marcado como editado e guarda o horário original, quem editou e quando.
- Relatório em uma página pronta para impressão ou para salvar em PDF.
- Abertura da localização no Google Maps.

## Tecnologias

- React 19
- Vite (rolldown-vite)
- Tailwind CSS (carregado via CDN no `index.html`)
- lucide-react (ícones)
- APIs do navegador: Geolocation, Battery Status, FileReader e localStorage
- ipapi.co (dados de IP e rede)

## Como rodar localmente

Pré-requisito: Node.js 20 ou superior.

```bash
git clone https://github.com/JhonathannHenrique/sistema-ponto.git
cd sistema-ponto
npm install
npm run dev       # http://localhost:5173
```

Outros comandos: `npm run build`, `npm run preview` e `npm run lint`.

O navegador pede permissão de localização na primeira batida. Fora do `localhost`, a Geolocation API só funciona em HTTPS.

## Acesso de teste

Usuários fictícios, criados só para testar o protótipo (definidos em `src/pages/Login.jsx`):

| Perfil | Usuário | Senha |
| --- | --- | --- |
| Administrador | `admin` | `admin123` |
| Colaborador | `jhonathan` | `jhonathan123` |
| Colaborador | `laura` | `laura123` |

## Estrutura de pastas

```
src/
├── App.jsx              # carrega e salva os registros e escolhe o painel pelo perfil
├── pages/
│   ├── Login.jsx        # tela de acesso
│   ├── Colaborador.jsx  # bater ponto, justificar, anexar e histórico
│   └── Admin.jsx        # indicadores, tabela, detalhes, edição e relatório
├── components/
│   └── Shared.jsx       # modal reutilizável e ícone de anexo
└── utils/
    └── pontoUtils.js    # coleta de dados do dispositivo, formatação e base64
```

## Limitações e próximos passos

Por ser um protótipo, para uso real seria preciso:

- Back-end com banco de dados no lugar do `localStorage`.
- Autenticação de verdade (senhas com hash, JWT ou OAuth) em vez de usuários fixos no código.
- Validação dos registros no servidor.
- Política de privacidade e consentimento para a coleta de localização e dados do aparelho (LGPD).

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
