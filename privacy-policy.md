# Política de Privacidade — Contas do Mês

**Última atualização:** 28 de abril de 2026

Este aplicativo ("**Contas do Mês**") foi desenvolvido por Rodrigo Campos como uma ferramenta pessoal de organização financeira. Sua privacidade é importante. Este documento descreve quais dados são tratados pelo app e como.

## 1. Resumo

- ✅ **Não coletamos** seus dados pessoais em servidores próprios.
- ✅ Todas as suas contas, valores e datas ficam **armazenados apenas no seu dispositivo**.
- ✅ Não exigimos cadastro, login, e-mail ou nenhuma informação pessoal.
- ⚠️ Utilizamos o SDK do **Google AdMob** para exibir anúncios, que pode coletar identificadores de dispositivo para fins publicitários.

## 2. Dados armazenados localmente

O aplicativo armazena, **somente no seu dispositivo** (via `AsyncStorage`), as seguintes informações fornecidas por você:

- Descrições, valores e dias de vencimento das contas.
- Status de pagamento (pendente, pago, atrasado).
- Mês ativo e identificadores internos das notificações agendadas.

Esses dados **nunca saem do seu dispositivo**, exceto se você optar por exportá-los manualmente através do botão "Exportar backup" e compartilhá-los voluntariamente (e-mail, iCloud Drive, etc.).

Ao desinstalar o aplicativo, todos os dados locais são removidos pelo sistema operacional.

## 3. Notificações

O aplicativo agenda **notificações locais** no próprio dispositivo, processadas pelo iOS/Android. Nenhuma notificação remota (push) é enviada por servidores nossos.

## 4. Anúncios e Google AdMob

Para sustentar o desenvolvimento gratuito do app, utilizamos o **Google AdMob** para exibir anúncios (banners). O SDK do AdMob pode coletar:

- Identificador de publicidade do dispositivo (IDFA no iOS, AAID no Android).
- Endereço IP, tipo de dispositivo, sistema operacional, idioma.
- Eventos de exibição/clique nos anúncios.

Essas informações são tratadas pelo Google de acordo com a política de privacidade do Google:
- https://policies.google.com/privacy
- https://policies.google.com/technologies/ads

### Controle do usuário

- **iOS**: ao abrir o app pela primeira vez, você verá um pedido de permissão (App Tracking Transparency). Você pode aceitar ou recusar. Se recusar, ainda verá anúncios, porém não personalizados.
- **iOS**: você pode revisar a permissão em *Ajustes → Privacidade e Segurança → Rastreamento*.
- **Android**: você pode redefinir o ID de publicidade ou optar por não receber anúncios personalizados em *Configurações → Google → Anúncios*.

## 5. Crianças

O aplicativo **não é direcionado a crianças menores de 13 anos** e não coleta intencionalmente nenhum dado pessoal de menores.

## 6. Permissões solicitadas

| Permissão | Finalidade |
|-----------|------------|
| Notificações | Lembretes locais sobre contas a vencer ou vencidas. |
| Tracking (iOS) | Permitir personalização de anúncios via AdMob. |
| Acesso a arquivos | Apenas para salvar/abrir o backup JSON quando você solicita. |

Nenhuma outra permissão (contatos, localização, câmera, microfone, etc.) é utilizada.

## 7. Compartilhamento de dados

Não compartilhamos seus dados com terceiros, exceto:
- **Google AdMob**, conforme descrito na seção 4.
- **Você**, quando você mesmo escolhe exportar o backup e compartilhá-lo.

## 8. Alterações nesta política

Esta política pode ser atualizada eventualmente. A versão mais recente estará sempre disponível neste mesmo endereço, com a data de atualização no topo do documento.

## 9. Contato

Para dúvidas, sugestões ou solicitações relacionadas a esta política, entre em contato em:

📧 **rodrigocamposdf@gmail.com**

Ou abra uma issue no repositório do projeto:
🔗 https://github.com/rodrigocampos-apps/contas-do-mes

---

*Este aplicativo é fornecido "como está", sem garantias. Não nos responsabilizamos por decisões financeiras tomadas com base em informações exibidas pelo app. Sempre verifique seus extratos bancários oficiais.*
