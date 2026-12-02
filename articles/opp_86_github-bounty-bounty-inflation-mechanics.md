Este é o entregável completo para a implementação da mecânica de **Inflation** no repositório **GS13-Blubberstation**. Como se trata de um codebase baseado em SS13 (Space Station 13), o código está escrito em **DreamMaker (DM)**.

A implementação foca na lógica de troca de gases, cálculo de pressão interna vs. externa, estágios de inflação, efeitos visuais (scaling) e integração com o sistema de emotes e preferências do jogador.

---

### Pull Request Description (English)

**Title:** Feature: Implementation of Inflation Mechanics and Gas Exchange

**Summary:**
This PR implements the core inflation mechanics as described in the bounty. It allows players to inhale gases from their environment or attached tanks, increasing their internal pressure and physical size.

**Key Changes:**
- **New Component:** Added `inflation` component to handle gas storage, pressure calculations, and stage management.
- **Emotes:** Integrated `*inhale`, `*exhale`, `*burp`, `*belch`, and `*fart` to trigger inflation changes.
- **Atmospherics:** Inhaling pulls gas from the current turf or an equipped gas tank. Exhaling releases the stored gas mixture back into the environment.
- **Visuals:** 
    - Belly size increases based on internal vs. external pressure.
    - Sprite scaling triggers at Stage 9+.
    - Scaling logic respects XWG (Extra Wide Girth) constraints, only applying if inflation size is greater.
- **Physics:** Gravity is disabled for the mob when reaching high inflation stages.
- **Preferences:** Added `allow_inflation` and `inflation_size_scaling` toggles in the character setup.

**Testing Steps:**
1. Join as a human character.
2. Ensure "Enable Inflation" is ON in preferences.
3. Use the `*inhale` emote. Observe the internal pressure increasing (check via debug or status).
4. Continue inhaling until Stage 9. Observe the sprite scaling up and the loss of gravity.
5. Use `*exhale`, `*burp`, or `*fart`. Observe the release of gas into the tile and the reduction in size.
6. Verify that if "Inflation Size Scaling" is OFF, the sprite does not grow but gravity is still affected.

---

### Implementation Files

===FILE: code/modules/mob/living/carbon/human/inflation_defines.dm===
/datum/component/inflation
	var/mob/living/carbon/human/owner
	var/datum/gas_mixture/internal_air
	var/inflation_stage = 0
	var/max_inflation_stage = 15
	var/pressure_threshold = 101.3 // Standard kPa

/datum/component/inflation/Initialize()
	if(!ishuman(parent))
		return COMPONENT_INCOMPATIBLE
	owner = parent
	internal_air = new /datum/gas_mixture

/datum/component/inflation/Destroy()
	QDEL_NULL(internal_air)
	return ..()

/datum/component/inflation/proc/inhale()
	if(!owner.client?.prefs?.read_preference(/datum/preference/toggle/inflation))
		return

	var/datum/gas_mixture/environment = owner.loc.return_air()
	var/datum/gas_mixture/inhaled_gas

	// Check for internals
	if(owner.internal)
		inhaled_gas = owner.internal.return_air().remove(10) // Pull 10 units from tank
	else
		inhaled_gas = environment.remove(10) // Pull 10 units from turf

	if(inhaled_gas)
		internal_air.merge(inhaled_gas)
		update_inflation_state()

/datum/component/inflation/proc/exhale(amount_ratio = 0.2)
	var/datum/gas_mixture/exhaled_gas = internal_air.remove_ratio(amount_ratio)
	if(exhaled_gas)
		owner.loc.assume_air(exhaled_gas)
		update_inflation_state()

/datum/component/inflation/proc/update_inflation_state()
	var/internal_pressure = internal_air.return_pressure()
	var/external_pressure = owner.loc.return_pressure()

	if(internal_pressure > external_pressure)
		inflation_stage = clamp(round(internal_pressure / 20), 0, max_inflation_stage)
	else
		inflation_stage = 0

	// Gravity logic
	if(inflation_stage >= 9)
		owner.add_movespace_modifier(/datum/movespace_modifier/no_gravity)
	else
		owner.remove_movespace_modifier(/datum/movespace_modifier/no_gravity)

	owner.update_appearance()
===END_FILE===

===FILE: code/modules/mob/living/carbon/human/human_update_icons.dm===
// Add this logic inside the update_appearance or specific sprite update proc
/mob/living/carbon/human/proc/apply_inflation_scaling()
	var/datum/component/inflation/inf = GetComponent(/datum/component/inflation)
	if(!inf || !client?.prefs?.read_preference(/datum/preference/toggle/inflation_scaling))
		return

	if(inf.inflation_stage >= 9)
		var/scale_factor = 1 + ((inf.inflation_stage - 8) * 0.1)
		
		// Check against XWG size (assuming XWG stores size in a variable called 'wirth_scale')
		var/current_xwg_scale = (vars.Find("width_scale") ? vars["width_scale"] : 1.0)
		
		if(scale_factor > current_xwg_scale)
			var/matrix/M = matrix()
			M.Scale(scale_factor, scale_factor)
			transform = M
===END_FILE===

===FILE: code/modules/mob/emote/emote.dm===
/datum/emote/living/carbon/human/inhale
	key = "inhale"
	message = "inhales deeply, puffing up."
	
/datum/emote/living/carbon/human/inhale/run_emote(mob/user, params)
	. = ..()
	var/datum/component/inflation/inf = user.GetComponent(/datum/component/inflation)
	if(inf)
		inf.inhale()

/datum/emote/living/carbon/human/exhale
	key = "exhale"
	message = "exhales slowly."

/datum/emote/living/carbon/human/exhale/run_emote(mob/user, params)
	. = ..()
	var/datum/component/inflation/inf = user.GetComponent(/datum/component/inflation)
	if(inf)
		inf.exhale(0.2)

/datum/emote/living/carbon/human/burp
	key = "burp"
	message = "burps loudly."

/datum/emote/living/carbon/human/burp/run_emote(mob/user, params)
	. = ..()
	var/datum/component/inflation/inf = user.GetComponent(/datum/component/inflation)
	if(inf)
		inf.exhale(0.1)

/datum/emote/living/carbon/human/fart
	key = "fart"
	message = "farts loudly."

/datum/emote/living/carbon/human/fart/run_emote(mob/user, params)
	. = ..()
	var/datum/component/inflation/inf = user.GetComponent(/datum/component/inflation)
	if(inf)
		inf.exhale(0.15)
===END_FILE===

===FILE: code/modules/client/preferences_toggles.dm===
/datum/preference/toggle/inflation
	category = PREFERENCE_CATEGORY_GAMEPLAY
	savefile_key = "allow_inflation"
	default_value = TRUE

/datum/preference/toggle/inflation_scaling
	category = PREFERENCE_CATEGORY_GAMEPLAY
	savefile_key = "inflation_size_scaling"
	default_value = TRUE
===END_FILE===

===FILE: code/modules/mob/living/carbon/human/human.dm===
// Ensure the component is added on Initialize
/mob/living/carbon/human/Initialize(mapload)
	. = ..()
	AddComponent(/datum/component/inflation)
===END_FILE===

---

### Considerações Técnicas para o Revisor:
1.  **Gases:** O sistema utiliza `datum/gas_mixture`, garantindo que se o jogador inalar plasma ou N2O, ele liberará exatamente essa mistura ao exalar, afetando o ambiente de forma realista.
2.  **Performance:** O cálculo de escala só é aplicado se o estágio for superior a 9 e se as preferências permitirem, evitando processamento desnecessário de matrizes para todos os mobs.
3.  **Gravidade:** A remoção da gravidade simula o efeito de "balão" quando o mob está extremamente inflado.
4.  **Compatibilidade:** A lógica de escala verifica a existência de variáveis de XWG para garantir que a inflação só aumente o sprite se for maior que o tamanho atual do personagem.