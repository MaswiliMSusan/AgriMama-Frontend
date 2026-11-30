<script>
  import {
    Bot, Languages, MessageCircle, Paperclip, X, Plus, Send,
    Sparkles, Sprout, UserRound, Minimize2
  } from "lucide-svelte";
  import { api } from "#lib/services/api.js";

  let isOpen = $state(false);
  let messages = $state([]);
  let draft = $state("");
  let attachment = $state(null);
  let attachmentError = $state("");
  let conversationId = $state(null);
  let sending = $state(false);
  let errorMessage = $state("");
  let expandedTranslations = $state({});
  let nextMessageId = 0;
  let messageList;

  const suggestedQuestions = [
    "How can I improve the fertility of my soil?",
    "What can I do about pests on my maize?",
    "When is the best time to plant beans?",
  ];
  const hasMessages = $derived(messages.length > 0);

  function toggleTranslation(id) {
    expandedTranslations[id] = !expandedTranslations[id];
  }

  function startNewConversation() {
    messages = [];
    conversationId = null;
    draft = "";
    attachment = null;
    attachmentError = "";
    errorMessage = "";
    expandedTranslations = {};
  }

  function useSuggestedQuestion(question) {
    draft = question;
  }

  function removeAttachment() {
    attachment = null;
    attachmentError = "";
    const input = document.getElementById("agrimama-widget-image");
    if (input) input.value = "";
  }

  async function handleImageSelected(event) {
    const file = event.currentTarget.files?.[0];
    attachmentError = "";
    if (!file) return;

    if (!["image/jpeg", "image/png", "image/webp"].includes(file.type)) {
      attachment = null;
      attachmentError = "Please choose a JPG, PNG or WEBP image.";
      event.currentTarget.value = "";
      return;
    }
    if (file.size > 5 * 1024 * 1024) {
      attachment = null;
      attachmentError = "The image must be 5 MB or smaller.";
      event.currentTarget.value = "";
      return;
    }

    try {
      const dataUrl = await new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.onerror = () => reject(new Error("Could not read this image."));
        reader.readAsDataURL(file);
      });
      attachment = { name: file.name, type: file.type, dataUrl };
    } catch (error) {
      attachment = null;
      attachmentError = error?.message || "Could not read this image.";
    }
  }

  async function handleSubmit(event) {
    event.preventDefault();
    const messageText = draft.trim();
    if ((!messageText && !attachment) || sending) return;

    const submittedAttachment = attachment;
    const submittedText = messageText || "Please analyse this farm image and advise me on what you can see.";
    errorMessage = "";
    sending = true;
    draft = "";

    const farmerMessageId = ++nextMessageId;
    messages = [...messages, {
      id: farmerMessageId,
      role: "farmer",
      text: submittedText,
      image: submittedAttachment?.dataUrl || null,
    }];

    try {
      const data = await api.post("/assistant/chat", {
        message: submittedText,
        conversationId,
        channel: "dashboard",
        image: submittedAttachment?.dataUrl || null,
        imageMimeType: submittedAttachment?.type || null,
        imageName: submittedAttachment?.name || null,
      });

      if (!data?.success || !data?.message?.assistant) {
        throw new Error(data?.error || "AgriMama could not prepare a response. Please try again.");
      }

      conversationId = data.conversationId ?? conversationId;
      attachment = null;
      attachmentError = "";
      const input = document.getElementById("agrimama-widget-image");
      if (input) input.value = "";

      messages = [...messages, {
        id: ++nextMessageId,
        role: "assistant",
        text: data.message.assistant,
        translation: data.message.assistantTranslation || null,
        language: data.interpretation?.responseLanguage || data.interpretation?.detectedLanguage || "en",
        followUpQuestions: Array.isArray(data.interpretation?.followUpQuestions)
          ? data.interpretation.followUpQuestions : [],
      }];
    } catch (error) {
      messages = messages.filter((item) => item.id !== farmerMessageId);
      draft = messageText;
      errorMessage = error?.message || "We could not send your question. Please check your connection and try again.";
    } finally {
      sending = false;
    }
  }

  $effect(() => {
    messages.length;
    if (messageList) messageList.scrollTop = messageList.scrollHeight;
  });

  // Allow dashboard quick-question chips to open this popup and prefill a question.
  $effect(() => {
    const openChat = (event) => {
      isOpen = true;
      if (event?.detail?.question) draft = event.detail.question;
    };
    window.addEventListener("agrimama:open-chat", openChat);
    return () => window.removeEventListener("agrimama:open-chat", openChat);
  });
</script>

<div class="agrimama-chat-widget">
  {#if isOpen}
    <section class="chat-window" role="dialog" aria-label="Chat with AgriMama" aria-modal="false">
      <header class="chat-header">
        <div class="brand-mark"><Sprout size={20} /></div>
        <div class="chat-title">
          <strong>Ask AgriMama</strong>
          <span>Your farming companion</span>
        </div>
        <div class="header-actions">
          <button type="button" class="header-icon" onclick={startNewConversation} aria-label="New conversation" title="New conversation"><Plus size={18} /></button>
          <button type="button" class="header-icon" onclick={() => (isOpen = false)} aria-label="Minimise chat" title="Minimise"><Minimize2 size={18} /></button>
          <button type="button" class="header-icon" onclick={() => (isOpen = false)} aria-label="Close chat" title="Close"><X size={19} /></button>
        </div>
      </header>

      {#if !hasMessages}
        <div class="welcome">
          <div class="welcome-icon"><Sparkles size={22} /></div>
          <h3>How can I help your farm today?</h3>
          <p>Ask in English, Kiswahili or Dholuo. You can also attach a crop photo.</p>
          <div class="suggestions">
            {#each suggestedQuestions as question}
              <button type="button" onclick={() => useSuggestedQuestion(question)}>{question}</button>
            {/each}
          </div>
        </div>
      {:else}
        <div class="messages" bind:this={messageList} aria-live="polite">
          {#each messages as message (message.id)}
            <article class="message" class:farmer={message.role === "farmer"}>
              <div class="avatar" class:farmer-avatar={message.role === "farmer"}>
                {#if message.role === "farmer"}<UserRound size={15} />{:else}<Bot size={16} />{/if}
              </div>
              <div class="message-body">
                <div class="message-name">{message.role === "farmer" ? "You" : "AgriMama"}
                  {#if message.role === "assistant" && message.language !== "en"}
                    <small>{message.language === "sw" ? "Kiswahili" : message.language === "dholuo" ? "Dholuo" : message.language}</small>
                  {/if}
                </div>
                <div class="bubble">
                  {#if message.image}<img src={message.image} alt="Photo attached to your question" />{/if}
                  <p>{message.text}</p>
                </div>
                {#if message.role === "assistant" && message.translation}
                  <button class="translation-toggle" type="button" onclick={() => toggleTranslation(message.id)}>
                    <Languages size={13} />{expandedTranslations[message.id] ? "Hide English translation" : "View English translation"}
                  </button>
                  {#if expandedTranslations[message.id]}
                    <div class="translation"><strong>English translation</strong><p>{message.translation}</p></div>
                  {/if}
                {/if}
                {#if message.role === "assistant" && message.followUpQuestions?.length}
                  <div class="followups">
                    {#each message.followUpQuestions as question}
                      <button type="button" onclick={() => useSuggestedQuestion(question)}>{question}</button>
                    {/each}
                  </div>
                {/if}
              </div>
            </article>
          {/each}
          {#if sending}
            <div class="typing"><Bot size={16} /> AgriMama is thinking…</div>
          {/if}
        </div>
      {/if}

      {#if errorMessage}<div class="error" role="alert">{errorMessage}</div>{/if}
      <form class="composer" onsubmit={handleSubmit}>
        {#if attachment}
          <div class="attachment">
            <img src={attachment.dataUrl} alt="Selected crop preview" />
            <span>{attachment.name}</span>
            <button type="button" onclick={removeAttachment} aria-label="Remove photo"><X size={15} /></button>
          </div>
        {/if}
        {#if attachmentError}<p class="attachment-error">{attachmentError}</p>{/if}
        <div class="input-row">
          <label class="attach" for="agrimama-widget-image" title="Attach a crop photo"><Paperclip size={18} /></label>
          <input id="agrimama-widget-image" class="sr-only" type="file" accept="image/jpeg,image/png,image/webp" capture="environment" onchange={handleImageSelected} disabled={sending} />
          <textarea bind:value={draft} rows="1" placeholder="Ask about your crops…" disabled={sending}
            onkeydown={(event) => { if (event.key === "Enter" && !event.shiftKey) { event.preventDefault(); handleSubmit(event); } }}></textarea>
          <button class="send" type="submit" disabled={(!draft.trim() && !attachment) || sending} aria-label="Send message"><Send size={17} /></button>
        </div>
        <div class="composer-hint">English · Kiswahili · Dholuo · Photos up to 5 MB</div>
      </form>
    </section>
  {/if}

  <button class="floating-trigger" type="button" onclick={() => (isOpen = !isOpen)} aria-expanded={isOpen} aria-label={isOpen ? "Close AgriMama chat" : "Ask AgriMama"}>
    {#if isOpen}<X size={21} />{:else}<MessageCircle size={21} /><span>Ask AgriMama</span>{/if}
  </button>
</div>

<style>
  .agrimama-chat-widget { position:fixed; right:24px; bottom:24px; z-index:1000; font-family:inherit; }
  .floating-trigger { display:flex; align-items:center; justify-content:center; gap:9px; min-height:52px; padding:0 20px; border:0; border-radius:999px; background:#237448; color:#fff; box-shadow:0 7px 22px rgba(20,75,43,.25); font:inherit; font-size:14px; font-weight:750; cursor:pointer; }
  .floating-trigger:hover { background:#185d37; }
  .chat-window { position:absolute; right:0; bottom:66px; display:flex; flex-direction:column; width:min(390px, calc(100vw - 28px)); height:min(590px, calc(100dvh - 115px)); overflow:hidden; border:1px solid #dfe9df; border-radius:16px; background:#fff; box-shadow:0 15px 50px rgba(24,61,37,.22); }
  .chat-header { display:flex; align-items:center; gap:10px; padding:13px 14px; background:#237448; color:white; }
  .brand-mark { display:grid; place-items:center; width:36px; height:36px; border-radius:11px; background:rgba(255,255,255,.16); }
  .chat-title { display:grid; flex:1; gap:2px; }
  .chat-title strong { font-size:14px; }
  .chat-title span { color:#e1f0e4; font-size:10px; }
  .header-actions { display:flex; gap:3px; }
  .header-icon { display:grid; place-items:center; width:31px; height:31px; border:0; border-radius:7px; background:transparent; color:white; cursor:pointer; }
  .header-icon:hover { background:rgba(255,255,255,.15); }
  .welcome { display:flex; flex:1; flex-direction:column; align-items:center; justify-content:center; padding:22px 18px; text-align:center; overflow:auto; }
  .welcome-icon { display:grid; place-items:center; width:46px; height:46px; margin-bottom:12px; border-radius:14px; background:#eaf5e9; color:#28794b; }
  .welcome h3 { margin:0; color:#263b2d; font-size:16px; }
  .welcome p { margin:7px 0 15px; color:#77847a; font-size:11px; line-height:1.6; }
  .suggestions { display:grid; width:100%; gap:7px; }
  .suggestions button,.followups button { padding:9px 10px; border:1px solid #e1ebe0; border-radius:8px; background:#fbfdfb; color:#405448; font:inherit; font-size:11px; line-height:1.4; text-align:left; cursor:pointer; }
  .suggestions button:hover,.followups button:hover { border-color:#a9cfb0; background:#f3f8f2; }
  .messages { display:flex; flex:1; flex-direction:column; gap:15px; padding:15px 12px; overflow-y:auto; }
  .message { display:flex; align-items:flex-start; gap:7px; }
  .message.farmer { flex-direction:row-reverse; }
  .avatar { display:grid; flex:0 0 28px; place-items:center; width:28px; height:28px; border-radius:9px; background:#e9f3e8; color:#28794b; }
  .farmer-avatar { background:#edf0ed; color:#6d7c70; }
  .message-body { min-width:0; max-width:calc(100% - 35px); }
  .message-name { display:flex; align-items:center; gap:6px; margin:1px 0 5px; color:#34483a; font-size:10px; font-weight:700; }
  .message-name small { padding:2px 5px; border-radius:4px; background:#f0f5ef; color:#77927c; font-size:8px; font-weight:600; }
  .bubble { padding:9px 11px; border:1px solid #e4ebe3; border-radius:3px 10px 10px 10px; background:#f7f9f6; }
  .farmer .bubble { border-color:#e2eee2; border-radius:10px 3px 10px 10px; background:#f0f7ef; }
  .bubble p,.translation p { margin:0; color:#34483a; font-size:11px; line-height:1.65; white-space:pre-wrap; overflow-wrap:anywhere; }
  .bubble img { display:block; width:min(100%,230px); max-height:180px; margin-bottom:7px; border-radius:7px; object-fit:contain; }
  .translation-toggle { display:inline-flex; align-items:center; gap:5px; margin-top:5px; padding:3px 0; border:0; background:transparent; color:#28794b; font:inherit; font-size:9px; font-weight:700; cursor:pointer; }
  .translation { padding:8px 9px; margin-top:4px; border-left:2px solid #a8c9a9; background:#f7faf6; }
  .translation strong { display:block; margin-bottom:4px; color:#77927c; font-size:8px; text-transform:uppercase; }
  .followups { display:grid; gap:5px; margin-top:7px; }
  .followups button { font-size:10px; }
  .typing { display:flex; align-items:center; gap:7px; color:#78867b; font-size:10px; }
  .error { padding:8px 10px; margin:0 11px 8px; border-radius:7px; background:#fff5f3; color:#a34e42; font-size:10px; line-height:1.5; }
  .composer { padding:10px; border-top:1px solid #e7eee6; background:#fff; }
  .input-row { display:flex; align-items:flex-end; gap:7px; }
  .input-row textarea { flex:1; min-width:0; min-height:39px; max-height:100px; resize:vertical; padding:10px; border:1px solid #e1eae0; border-radius:9px; outline:none; background:#f8faf7; color:#34483a; font:inherit; font-size:11px; line-height:1.5; }
  .input-row textarea:focus { border-color:#9fc4a3; }
  .attach,.send { display:grid; flex:0 0 auto; place-items:center; width:38px; height:38px; border:0; border-radius:9px; cursor:pointer; }
  .attach { background:#edf6ee; color:#28794b; }
  .send { background:#28794b; color:white; }
  .send:disabled { background:#a9bca9; cursor:not-allowed; }
  .composer-hint { padding:6px 2px 0; color:#929d94; font-size:9px; }
  .attachment { display:flex; align-items:center; gap:8px; padding:6px; margin-bottom:8px; border:1px solid #e1ebe0; border-radius:8px; background:#f8faf7; }
  .attachment img { width:38px; height:38px; border-radius:5px; object-fit:cover; }
  .attachment span { flex:1; overflow:hidden; color:#526357; font-size:10px; text-overflow:ellipsis; white-space:nowrap; }
  .attachment button { display:grid; place-items:center; width:27px; height:27px; border:0; border-radius:6px; background:#edf2ec; color:#657468; cursor:pointer; }
  .attachment-error { margin:0 0 7px; color:#a34e42; font-size:10px; }
  .sr-only { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0; }
  @media(max-width:480px) { .agrimama-chat-widget { right:14px; bottom:14px; } .chat-window { height:min(610px,calc(100dvh - 95px)); bottom:63px; } }
</style>
