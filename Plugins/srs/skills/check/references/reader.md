# Prompt for the reader

Replace `<folder>` with the full path of `srs-check/`, and give the rest as it stands.

> <folder>/srs.md is a specification that will be built from its text alone, by somebody who cannot ask. Work through it section by section, slowly, and list every fault of the text that a user, an owner or somebody paying would notice in the product. Read nothing else.
>
> Look in each section for:
> - **What goes wrong or changes:** for each thing that lives over time and each state it can be in, somebody changes their mind, two act at once, a date passes, it is lost or found again, a price or rule changes, the network was away. Above all an approval, price, reservation or permission that was right when it was given and is wrong now.
> - **Contradictions:** compare tables, state lists, rights, flows, rules and scenarios that concern the same thing.
> - **Rules without effect, undefined terms, and numbers** where it is unclear from when, in which time zone, or inclusive or not. Do the arithmetic.
> - **Rights:** which role may do and see each thing, also customers and other systems, who approves what, and who may approve their own request.
> - **Users from beginning to end:** the first login, a lost password or device, several roles or workplaces, somebody who leaves.
> - **Personal and secret information:** where it is stored and copied, logs, messages and files included, who sees it, when it must be gone, and what must be kept that contains it.
> - **Main flows that cannot be finished,** and money: who is charged what, when, and how a mistake is corrected.
> - **Trying it out:** what is missing to start it, fill it with data, act as each role, move the clock and see what it sends.
>
> Search the whole text for an answer before you list something as missing. Leave out technical choices and matters of taste. Mark each "must" (money, access, privacy, lost data, law, or a main flow cannot be finished) or "minor".
>
> Write <folder>/findings.json: [{"weight":"must|minor","place":"IDs or sections","fault":"what the text says or does not say, in one or two sentences","harm":"who is hurt by a wrong guess, and how"}]. End with the number of findings only.
