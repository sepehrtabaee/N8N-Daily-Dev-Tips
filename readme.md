## Daily Dev Tips (n8n workflow)

This repo contains an n8n workflow (`Daily Dev Tips.json`) that **generates a new “daily dev tip” post on a schedule and sends it to Telegram**. It also uses **embeddings + vector search** to avoid repeating topics that are too similar to recent posts.

## What it does

- **Runs on a schedule** (cron): `0 0 8,18 * * *` (twice daily at 08:00 and 18:00).
- **Creates a new post idea + caption** using an AI Agent (OpenAI chat model).
- **Checks similarity** against previous posts using embeddings + vector retrieval, and iterates its idea if it’s too close.
- **Edits the final caption** to be educational/informative and under 2,000 characters.
- **Sends the caption to Telegram** (text message).
- **Stores the post** (caption + category) in Postgres and inserts an embedding record for future similarity checks.

## Workflow overview (node-by-node)

- **Schedule Trigger**: kicks off the workflow on the cron above.
- **AI Agent**:
  - Generates a JSON output: `{ caption, category, artistprompt }`
  - Uses tools to avoid repeats:
    - `Fetch Recent Posts` (Postgres tool): selects the last ~30 posts (used as grounding/context).
    - `Fetch Last Category` (Postgres tool): fetches the last used category so the agent can diversify categories.
    - `Find Similar Posts` (Vector Store tool): retrieves top 3 similar posts using embeddings (semantic similarity).
- **Caption Editor (OpenAI)**: rewrites the caption to sound human, educational (not promotional), and < 2,000 chars.
- **Telegram**
  - **Send a text message**: sends the final caption to the configured chat.
  - **Artist** + **Send a photo message**: generates an image and sends it to Telegram (alongside the text caption). If you don’t want images, disable these two nodes.
- **Postgres**
  - `Insert rows in a table` (`posts`): stores `{ caption, category }`.
  - `Default Data Loader` → `Embeddings OpenAI1` → `Postgres PGVector Store` (`posts_vectors`): creates and stores an embedding for the new post content.
  - `Update Post Ids in the Vector Table`: backfills `post_id` for newly inserted vector rows that don’t have it set.

## Workflow Screenshot

![Workflow screenshot (@images/Workflow.png)](images/Workflow.png)

`@images/Workflow.png`

## Data model (Postgres)

The workflow expects two tables: one for posts and one for embeddings (vector store).

```sql
-- Enum Types
create type public.PostCategories as enum (
  'Coding Tip',
  'AI Tools',
  'GitHub Project',
  'Dev Meme',
  'Productivity Tip'
);

create table public.posts (
  id serial primary key,
  category public.PostCategories null,
  caption text null,
  image text null,
  created_at timestamp without time zone default CURRENT_TIMESTAMP
);

create table public.posts_vectors (
  id uuid primary key default gen_random_uuid(),
  post_id integer null references public.posts(id),
  content text not null,
  metadata jsonb null,
  embedding public.vector not null,
  created_at timestamp with time zone default now()
);

create index if not exists idx_posts_vectors_embedding
on public.posts_vectors using ivfflat (embedding) with (lists = 100);
```

## Requirements

- **n8n** with the LangChain nodes available (nodes used include OpenAI chat model, embeddings, agent, structured output parser, vector store).
- **OpenAI API credentials**:
  - Chat model used in the export: `gpt-5.1`
  - Image model used for the Artist node: `gpt-image-1`
  - Embeddings node: OpenAI embeddings (configured via n8n OpenAI credentials)
- **Postgres** with pgvector enabled (for `posts_vectors.embedding`).
- **Supabase** credentials (used by the workflow’s `Find Similar Posts` vector store tool as exported).
- **Telegram Bot** credentials (n8n Telegram node).

## Setup

1. **Create the database schema**
   - Ensure Postgres has `pgvector` installed/enabled.
   - Create `PostCategories`, `posts`, and `posts_vectors` (see SQL above).

2. **Import the workflow**
   - In n8n, go to **Workflows → Import from File** and select `Daily Dev Tips.json`.

3. **Configure credentials in n8n**
   - **OpenAI**: set your OpenAI credential used by:
     - `OpenAI Chat Model1`
     - `Caption Editor`
     - `Embeddings OpenAI` / `Embeddings OpenAI1`
     - (Optional) `Artist`
   - **Postgres**: set the connection used by:
     - `Fetch Recent Posts`
     - `Fetch Last Category`
     - `Insert rows in a table`
     - `Postgres PGVector Store`
     - `Update Post Ids in the Vector Table`
   - **Supabase**: set the credential used by `Find Similar Posts` (as exported).
   - **Telegram**: set the bot credential used by `Send a text message` (and optional `Send a photo message`).

4. **Set your Telegram destination**
   - Update the `chatId` in the Telegram nodes to your target chat/channel.

5. **Enable the workflow**
   - The workflow export has `active: false`. Turn it on in n8n when ready.

## Notes / customization

- **Schedule**: change the cron expression in `Schedule Trigger` to control frequency/timezone.
- **Uniqueness behavior**: tune similarity sensitivity by adjusting:
  - how many posts are retrieved (e.g., `Fetch Recent Posts` limit)
  - vector search `topK` in `Find Similar Posts`
  - the agent prompt instructions around “similar enough”
- **Images**: the workflow includes image generation + Telegram photo sending. If you don’t want images, disable `Artist` and `Send a photo message`.


