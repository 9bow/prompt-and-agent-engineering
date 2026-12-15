# Pre-release checklist for prompts {#14-}

<span id="15"></span>First, determine which features the model extracts, and what decisions can be made in the code. Then, compare the old and new prompts using a set of examples with known answers (for example, descriptions of photographs along with the solutions provided by the moderators).

- Has it been determined when to allow publication (`true`), prohibit it (`false`), or pass the decision to the moderator (`null`)?
- Have the rules for publishing in the request to the model, as well as all the fields describing the photo, been preserved after applying the chat template and trimming the length of the content?
- When you changed the order of the blocks in the prompt, were the text of the blocks, the separators, the roles of the messages, and the format of the responses still the same?
- Are the model versions and runtimes preserved? Are the decoding parameters and the set of seeds for random sampling also preserved?
- Have the responses that couldn’t be parsed as JSON, false permissions, and false bans been taken into consideration separately?
- How many times did the system give permission instead of requiring manual verification? How often did it return `null`, even though there was enough data to solve the problem?
- Does the test set include photographs with a single basis for prohibition, without any blocking features, and with incomplete data?
- Is the number of examples and the denominator for each metric specified? Repeated runs on describing the same photograph with different seeds show how often the response changes for that particular photograph.

**How to choose the denominator?** In the experiment with four descriptions of photographs, two descriptions required manual verification. In both cases, the value of `Violence` was unknown. When the field was missing, the model returned `true` and allowed the publication. What percentage of mandatory verifications were missed due to automatic approval? One out of two, or 50%. What percentage of all records consisted of such errors? One out of four, or 25%. The numbers are the same, but the questions are different.

<span id="16"></span>If we move the blocks of the prompt at the same time and remove the description associated with the photo, then it’s not possible to assign a changed label to one of the modified elements. Please refer to [the four options for experimentation](#2) for more details.

<span id="17"></span>Save the selected prompt along with the test queries, expected responses, and model settings. You can proceed to the [first task of the agent](#agent-development). For analyzing a particular case, there are [examples of classification methods](#9_1) and [information about the request format](#appendix-a_1).
