<html><body>
<!--StartFragment--><h1 data-start="2160" data-end="2193" class="">SecurityDefinitionRequest (CME)</h1>
<p data-start="2195" data-end="2332" class="">This page documents how to use the <code data-start="2230" data-end="2260">SecurityDefinitionRequestApi</code> to request security definitions for option strategies (COMBO) from CME.</p>
<h2 data-start="2334" data-end="2355" class="">📌 Required Fields</h2>
<p data-start="2357" data-end="2383" class="">To create a valid request:</p>
<div class="overflow-x-auto contain-inline-size">
Field | Description
-- | --
account | Must match the active PartyRequest on the CME session
securitySubType | Set to "COMBO" (required by CME)
destination | Exchange destination. "CME_OPT" was certified. Must match your server config
legList | Must contain at least two legs, defined below

</div>
<h2 data-start="2997" data-end="3025" class="">✅ Convenience Constructor</h2>
<p data-start="3027" data-end="3086" class="">Use <code data-start="3031" data-end="3063">ComboSecurityDefinitionRequest</code> to reduce boilerplate:</p>
<pre class="overflow-visible!" data-start="3088" data-end="3494"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"></div></pre><!--EndFragment-->
</body>
</html>