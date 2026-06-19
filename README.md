# Tema GLCtech para Zabbix 7.4.11

Tema completo, compilado a partir do SASS oficial do Zabbix (não é um CSS "por cima" —
substitui de fato a paleta em todos os componentes: menu, dashboards, tabelas, formulários,
botões, gráficos, gauges, mapa, etc.) com a paleta da GLCtech e os logos novos embutidos.

## Paleta aplicada
- Fundo principal: `#2d2d2d`
- Fundo mais escuro (body): `#242424`
- Hover / campos: `#383838`
- Bordas: `#484848`
- Cor de destaque (links, botões, seleção): `#e6262c`
- Hover do destaque: `#ff4a50`
- Texto: `#ffffff` / `#c9c9c9` / `#909090`
- Fontes: títulos em **Syne**, corpo em **DM Sans** (carregadas via Google Fonts no próprio CSS)

## Arquivos deste pacote
1. **glctech-theme.css** — o tema pronto, já com os 2 logos (extraídos das suas imagens)
   embutidos em base64 (não precisa subir arquivos de imagem separados).
2. **zbase_patch.diff** — patch de 2 linhas para o Zabbix "aprender" que o tema existe
   e aparecer na lista de seleção (Administração → Usuários → perfil, ou Aparência geral).

## Passo a passo de instalação no servidor

1. Copie o CSS para a pasta de estilos do Zabbix:
   ```bash
   cp glctech-theme.css /usr/share/zabbix/assets/styles/glctech-theme.css
   ```
   (ajuste o caminho para onde estiver sua instalação, ex.: `/var/www/html/zabbix/assets/styles/`)

2. Registre o tema no PHP. Abra:
   ```
   ui/include/classes/core/ZBase.php
   ```
   e localize o método `getThemes()` (por volta da linha 372). Aplique o patch
   `zbase_patch.diff`, ou edite manualmente para ficar assim:

   ```php
   public static function getThemes() {
       return [
           'blue-theme' => _('Blue'),
           'dark-theme' => _('Dark'),
           'glctech-theme' => _('GLCtech'),
           'hc-light' => _('High-contrast light'),
           'hc-dark' => _('High-contrast dark')
       ];
   }

   public static function getColorScheme(string $theme): string {
       return match ($theme) {
           'dark-theme', 'hc-dark', 'glctech-theme' => ZBX_COLOR_SCHEME_DARK,
           default => ZBX_COLOR_SCHEME_LIGHT
       };
   }
   ```

3. (Opcional, recomendado) Defina como tema padrão do sistema em:
   ```
   ui/include/defines.inc.php
   ```
   trocando:
   ```php
   define('ZBX_DEFAULT_THEME', 'blue-theme');
   ```
   por:
   ```php
   define('ZBX_DEFAULT_THEME', 'glctech-theme');
   ```

4. Defina o tema padrão da instância em **Administração → Geral → Aparência** → "Tema padrão" →
   escolha **GLCtech**. Cada usuário também pode escolher individualmente em seu perfil.

5. Limpe o cache de assets do navegador (Ctrl+Shift+R) após aplicar.

## Observações importantes

- Este tema foi **compilado a partir do SASS oficial** (`sass/stylesheets/sass/`), então
  cobre praticamente 100% dos componentes da interface (não é um override parcial).
- Os logos usados foram extraídos das duas imagens que você enviou: a versão larga
  e transparente para o cabeçalho/sidebar expandida, e o ícone circular recortado da
  versão quadrada para a sidebar compacta.
- Se quiser que eu gere também as variantes **High-contrast** (claro/escuro) com a mesma
  marca, ou ajuste tons específicos (ex. severidade de problemas, gráficos), é só pedir.
- Se você não tiver acesso para editar `ZBase.php` no servidor (ex. ambiente gerenciado),
  ainda dá pra usar o tema "Dark" como base e só forçar este CSS via um custom CSS
  carregado depois — me avisa que eu preparo essa alternativa sem precisar mexer em PHP.
