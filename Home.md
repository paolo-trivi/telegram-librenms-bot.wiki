## ⚙️ 1. Prerequisiti

- ✅ LibreNMS installato e funzionante
- ✅ PHP 8.0+ con estensione `curl`
- ✅ Accesso al terminale (Linux/Unix)
- ✅ Comandi disponibili: `ping`, `traceroute`, `nmap`, `nslookup`
- ✅ Un bot Telegram creato tramite [@BotFather](https://t.me/botfather)

---

## 🤖 2. Crea il tuo bot Telegram

1. Apri [@BotFather](https://t.me/botfather)
2. Esegui `/newbot`
3. Dai un nome e uno username (es. `NMS_AlertBot`)
4. Copia il **token** che ti viene restituito

Per recuperare `chat_id` e (se necessario) `message_thread_id`:
- Invia un messaggio al tuo bot (in chat privata o in un gruppo dove l'hai aggiunto)
- Poi visita questo URL nel browser (sostituendo `<TOKEN>` con quello reale):

```
https://api.telegram.org/bot<TOKEN>/getUpdates
```

Cerca nel JSON restituito:
- `"chat": { "id": ... }` → è il `chat_id`
- `"message_thread_id": ...` → se usi thread nei gruppi

---

## 🗂️ 3. Clona il progetto

```bash
git clone https://github.com/paolo-trivi/telegram-librenms-bot.git
cd telegram-librenms-bot
```

---

## ✏️ 4. Configura lo script

Apri il file `TelegramBot_v0.2.php` e modifica le seguenti righe:

```php
$botToken = 'INSERISCI_TOKEN_BOT';
$librenmsUrl = 'http://nms.example.net';  // https://nms.example.com:port
$librenmsToken = 'INSERISCI_TOKEN_API_LIBRENMS';
$allowedChatIds = [12345678, -100987654321]; // ID della tua chat o gruppo
$allowedThreads = [null, 24]; // Opzionale: ID thread nel gruppo
```

📌 Per ottenere il token API in LibreNMS:  
→ *Impostazioni utente* → *API Settings* → *Generate API Token*

---

## 🚀 5. Avvia il bot

Lancia lo script con:

```bash
php bot.php
```

Per tenerlo attivo anche dopo il logout, puoi usare `screen`:

```bash
screen -S telegrambot
php bot.php
# Ctrl+A / D per staccare la sessione
```

Oppure crea un servizio systemd.

---

## 🧪 6. Test

Apri la chat (privata o gruppo) dove è presente il bot e prova:

```text
/help
/list
/ack 1234 alert preso in carico
/ping 8.8.8.8
```

---

## 🚡 Supporto

Per problemi o suggerimenti:
- Apri una issue su GitHub

---

## 📌 Link utili

- [LibreNMS API Docs](https://docs.librenms.org/API/API-Docs/)
- [Telegram Bot API – getUpdates](https://core.telegram.org/bots/api#getupdates)

