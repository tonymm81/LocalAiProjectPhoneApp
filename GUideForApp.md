# AI Given Guide

## Tavoite

React Native -sovellusta ei rakenneta kopioimalla Python-sovelluksen rakennetta 1:1.

Kopioidaan ominaisuudet ja toiminnallisuus, mutta pidetään TypeScript-rakenne yksinkertaisempana.

Tavoitteena on:

- Selkeä API-kerros
- Selkeät TypeScript-interfacet
- Kevyt tallennuskerros
- Looginen näkymärakenne
- Helppo ylläpidettävyys

---

# Suunnittelukansio

Luo projektin juureen kansio:

```text
planning/
```

Suositellut tiedostot:

```text
planning/

01_features.md
02_api.md
03_data_models.md
04_storage.md
05_navigation.md
06_python_mapping.md
```

---

# 01_features.md

Listaa kaikki ominaisuudet joita mobiilisovelluksen pitää tukea.

Esimerkki:

```text
- Luo keskustelu
- Jatka keskustelua
- Poista keskustelu
- Vaihda agentti
- Lähetä prompti
- Näytä lähteet
- Näytä analytiikka
- Näytä server stats
- Tiedoston lataus
```

Tämä toimii koko projektin vaatimusmäärittelynä.

---

# 02_api.md

Tärkein tiedosto.

Kirjaa kaikki backend-endpointit.

Esimerkki:

## POST /generate

Request

```json
{
  "agent_id": "assistant",
  "prompt": "hello"
}
```

Response

```json
{
  "request_id": "123",
  "response": "hello world"
}
```

## GET /agents

Response

```json
[
  {
    "id": "assistant",
    "name": "Assistant"
  }
]
```

Dokumentoi kaikki käytössä olevat endpointit samalla tavalla.

---

# 03_data_models.md

Listaa TypeScript-interfacet.

Esimerkki:

```ts
Conversation
Message
Agent
Analytics
ServerStats
GenerateResponse
```

Kun API on dokumentoitu, näiden suunnittelu on helppoa.

---

# 04_storage.md

Mitä tallennetaan puhelimen paikalliseen muistiiin.

Esimerkki:

```text
Conversations
SelectedAgent
Settings
ServerAddress
```

Ensisijainen tallennusratkaisu:

```text
AsyncStorage
```

Vasta myöhemmin harkitaan SQLitea jos sille on oikea tarve.

---

# 05_navigation.md

Käyttäjän kulku sovelluksessa.

Esimerkki:

```text
Home
 ├─ Conversations
 ├─ Agents
 ├─ Settings

Conversation
 ├─ Chat
 ├─ Sources
 ├─ Analytics

Server
 ├─ Stats
```

Tämä auttaa suunnittelemaan React Navigation -rakenteen.

---

# 06_python_mapping.md

Vertailu Python-sovelluksen ja React Native -sovelluksen välillä.

Esimerkki:

Python:

```text
dialogs/prompt_window.py
```

React Native:

```text
screens/ChatScreen.tsx
```

Python:

```text
widgets/server_monitor.py
```

React Native:

```text
screens/ServerScreen.tsx
```

Python:

```text
conversation_store.py
```

React Native:

```text
services/ConversationStorage.ts
```

Tämä helpottaa ominaisuuksien siirtämistä vanhasta projektista uuteen.

---

# Ehdotettu React Native -rakenne

```text
src/

  screens/
    ChatScreen
    ConversationsScreen
    AnalyticsScreen
    AgentsScreen
    ServerScreen

  services/
    ApiService
    ConversationService
    AnalyticsService
    ServerMonitorService

  storage/
    AsyncStorageService

  hooks/
    useChat
    useAnalytics
    useServerStats

  types/
    Conversation.ts
    Message.ts
    Agent.ts
```

---

# Arkkitehtuuriperiaate

Python-sovelluksen monimutkaista tietovarastorakennetta ei kopioida sellaisenaan.

TypeScriptissä suositaan:

- Interfaceja
- Service-luokkia
- Kevyttä tallennuskerrosta
- Selkeää vastuunjakoa

Esimerkki:

```ts
export interface Conversation {
    id: string;
    title: string;
    agentId: string;
    createdAt: string;
    updatedAt: string;
}
```

```ts
export interface Message {
    id: string;
    conversationId: string;
    role: "user" | "assistant";
    text: string;
    createdAt: string;
}
```