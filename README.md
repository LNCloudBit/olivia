# olivia
Assistente de investimentos e mesa de day-trade ao vivo com IA.



export default {
  async fetch(request, env) {
    const allowedOrigins = [
      "https://lncloudbit.github.io",
      "http://localhost",
      "http://127.0.0.1"
    ];

    const origin = request.headers.get("Origin") || "";
    const isAllowed = allowedOrigins.some((allowed) => origin.startsWith(allowed));

    const corsHeaders = {
      "Access-Control-Allow-Origin": isAllowed ? origin : allowedOrigins[0],
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type",
    };

    if (request.method === "OPTIONS") {
      return new Response(null, { headers: corsHeaders });
    }

    if (!isAllowed) {
      return new Response(JSON.stringify({ error: "Origem não autorizada" }), {
        status: 403,
        headers: { ...corsHeaders, "Content-Type": "application/json" },
      });
    }

    const url = new URL(request.url);

    // ROTA 1: Cotações da B3
    if (request.method === "GET" && url.pathname === "/quote") {
      const ticker = (url.searchParams.get("ticker") || "").trim().toUpperCase();
      if (!ticker) {
        return new Response(JSON.stringify({ error: "Parâmetro ticker obrigatório" }), {
          status: 400,
          headers: { ...corsHeaders, "Content-Type": "application/json" },
        });
      }

      try {
        const brapiUrl = new URL(`https://brapi.dev/api/quote/${encodeURIComponent(ticker)}`);
        if (env.BRAPI_TOKEN) {
          brapiUrl.searchParams.set("token", env.BRAPI_TOKEN);
        }

        const quoteRes = await fetch(brapiUrl.toString());
        const quoteData = await quoteRes.json();

        return new Response(JSON.stringify(quoteData), {
          status: quoteRes.status,
          headers: { ...corsHeaders, "Content-Type": "application/json" },
        });
      } catch (err) {
        return new Response(JSON.stringify({ error: "Erro ao consultar cotação" }), {
          status: 500,
          headers: { ...corsHeaders, "Content-Type": "application/json" },
        });
      }
    }

    // ROTA 2: Chat da OlivIA via Gemini
    if (request.method === "POST") {
      try {
        const body = await request.json();
        const geminiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent?key=${env.GEMINI_API_KEY}`;

        const response = await fetch(geminiUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(body),
        });

        const data = await response.text();
        return new Response(data, {
          status: response.status,
          headers: { ...corsHeaders, "Content-Type": "application/json" },
        });
      } catch (err) {
        return new Response(JSON.stringify({ error: "Erro ao processar requisição Gemini" }), {
          status: 500,
          headers: { ...corsHeaders, "Content-Type": "application/json" },
        });
      }
    }

    return new Response(JSON.stringify({ error: "Rota ou método não suportado" }), {
      status: 405,
      headers: { ...corsHeaders, "Content-Type": "application/json" },
    });
  },
};