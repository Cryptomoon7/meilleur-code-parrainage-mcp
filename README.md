# Meilleur Code Parrainage MCP server

[![mcptry](https://mcptry.com/badge/com.meilleurcodeparrainage/codes-parrainage)](https://mcptry.com/servers/com.meilleurcodeparrainage/codes-parrainage)
[![Meilleur Code Parrainage MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.meilleurcodeparrainage/codes-parrainage/badges/score.svg)](https://glama.ai/mcp/connectors/com.meilleurcodeparrainage/codes-parrainage)

Public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for **[Meilleur Code Parrainage](https://meilleurcodeparrainage.com/)**, a French-language directory of referral codes (codes de parrainage) verified on the brands' official pages: online banks, energy, crypto, shopping, telecom, insurance, travel, food delivery, paid surveys.

- **Endpoint:** `https://meilleurcodeparrainage.com/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Authentication:** none
- **Access:** free, read-only, no account, no API key, no personal data collected
- **Coverage:** referral programs available in France and French-speaking countries
- **User guide (FR):** https://meilleurcodeparrainage.com/assistants-ia/
- **Privacy policy:** https://meilleurcodeparrainage.com/confidentialite/
- **Terms of use:** https://meilleurcodeparrainage.com/cgu/
- **Legal notice:** https://meilleurcodeparrainage.com/mentions-legales/
- **Registry:** `com.meilleurcodeparrainage/codes-parrainage` on the [official MCP Registry](https://registry.modelcontextprotocol.io)

## Tools

| Tool | What it does |
| --- | --- |
| `trouver_codes` | Find referral codes (promo code, welcome bonus) by brand name or need, paginated (`limite`, `page`) |
| `obtenir_code` | Referral code and welcome bonus of one brand; `complet: true` adds conditions, payout delay and official source |
| `comparer_codes` | Compare the referral codes of 2 to 5 brands |
| `lister_codes_categorie` | List the referral codes of a category, or of the whole directory with `categorie: "toutes"`, paginated |
| `lister_meilleurs_codes` | Monthly selection of the best referral codes |
| `lister_categories` | Categories and number of verified codes |

All tools are read-only. Paginated tools state the total number of results and the next `page` to request, so the whole directory can be browsed. Tool names used before 26 November 2026 (`rechercher_offres`, `detail_offre`, `comparer_offres`, `offres_par_categorie`, `meilleures_offres`) still work. ChatGPT clients also get the standard `search` and `fetch` tools.

Every answer includes the URL of the Meilleur Code Parrainage page and of the brand's official page, so the terms can be checked before signing up. Gambling, casino and prediction-market offers are not served.

## Add it

**Claude:** Settings > Connectors > Add custom connector, URL `https://meilleurcodeparrainage.com/mcp`, no authentication.

**Other MCP clients (Cursor, VS Code, Windsurf…):**

```json
{
  "mcpServers": {
    "meilleur-code-parrainage": { "type": "http", "url": "https://meilleurcodeparrainage.com/mcp" }
  }
}
```

## Example prompts

- « Quel est le code de parrainage BoursoBank vérifié par Meilleur Code Parrainage ? »
- « Compare les offres de parrainage Fortuneo et BoursoBank. »
- « Quelles sont les meilleures offres de parrainage ce mois-ci ? »

## En français

Meilleur Code Parrainage est un annuaire francophone de **codes de parrainage vérifiés à la source** sur les pages officielles des marques. Ce serveur MCP permet à Claude, ChatGPT et aux autres assistants IA de trouver un code de parrainage, ses avantages pour le filleul et le parrain, ses conditions et sa date de vérification, avec le lien vers la fiche Meilleur Code Parrainage. Gratuit, en lecture seule, sans compte ni clé d'API. Mode d'emploi : https://meilleurcodeparrainage.com/assistants-ia/

## Other discovery files

- MCP server card: https://meilleurcodeparrainage.com/.well-known/mcp/server-card.json
- API catalog (RFC 9727): https://meilleurcodeparrainage.com/.well-known/api-catalog
- OpenAPI description of the public offers feed: https://meilleurcodeparrainage.com/.well-known/openapi-offres.json

## Contact

contact@meilleurcodeparrainage.com · https://meilleurcodeparrainage.com/contact/

## License

[MIT](LICENSE)
