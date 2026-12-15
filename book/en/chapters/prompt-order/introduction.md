# Part 3. How prompt order affects the answer {#llm}

## Which photo moderation prompts will we compare? {#_11}

Suppose your moderation policy prohibits publishing photos of famous people. A classifier occasionally approves one anyway. Would moving the rule ahead of the photo description change its decision? For a first pass, start with the [four-way comparison](#2), try the [classification template](#11_1) and work through the [checklist](#14-).

To test the impact of the order of the prompts, prepare two requests for each photograph. In the first request, prohibit the publication of photographs of famous people before describing the photograph itself. In the second request, allow the publication after the description of the photograph. Keep the same model, message roles, separators, and text for the blocks. Compare both solutions with the moderator’s pre-established solution.

## When to enforce a photo publication rule in code {#1-llm}

If the feature `famous_person` is a well-known condition, and this is the only condition required for prohibition, then the application can calculate `can_be_used = not famous_person`. The same value of the feature will always yield the same result. If you need to extract the feature from the description, the model can help with this step. Check separately how the model extracts the facts and which label the application assigns to these facts.

In the [next example](#2), we ask the model to decide for itself whether the image can be published or not. This way, we can check whether the model’s decision changes when the rules and descriptions of the image are rearranged.
