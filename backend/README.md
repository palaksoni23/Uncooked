# Uncook Backend

Node.js + Express server that sends AI Coach prompts to the Google Gemini API.

## Setup

1. Install the backend dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the backend directory and add your Gemini API key:

   ```ini
   GEMINI_API_KEY=your_gemini_api_key_here
   PORT=3001
   ```

   Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

3. Start the server:

   ```bash
   node index.js
   ```

   The server listens on port `3001` by default, or on the port configured by `PORT`.

## API endpoint

### `POST /coach`

Sends the supplied messages to Google Gemini and returns the generated reply.

**Request body**

Send a JSON object containing a `messages` array. Each item should include a `content` string:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Suggest a simple healthy dinner."
    }
  ]
}
```

The current backend joins the `content` values from all messages with newline characters and sends the combined text to Gemini as a single user prompt. The `role` field is accepted in the request shape but is not used to preserve separate conversation roles.

**Successful response**

A successful request returns the generated text in the `reply` field:

```json
{
  "reply": "Here is a simple healthy dinner idea..."
}
```

**Error responses**

- `400 Bad Request` — returned when the `messages` field is missing or falsy.

  ```json
  {
    "error": "No messages provided"
  }
  ```

- `500 Internal Server Error` — returned if the Gemini API request fails or the server encounters an error. The response contains an `error` message.

## Security

Keep your `GEMINI_API_KEY` private. Do not commit your real `.env` file or API key to the repository.
