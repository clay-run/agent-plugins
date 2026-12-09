# Cold outbound templates

Fill `<angle-bracket>` slots with fixed copy from the supplied context or the user's answers. Replace
`<firstNameFieldId>`, `<companyFieldId>`, and other field ids with real ids from `clay sequences audience`.
`<lead fact snippet>` is one AI snippet, written as described in `sequences-writing`. `Subject:` is the step's
subject field, not body text. Keep each template's line order. Write numbered items as one list with no blank lines
between items.

## Eligibility

A template is eligible when every angle-bracket slot in its subject and body, except its optional parts and derived
slots below, can be filled from the context or the user's answers. Its **Needs** line summarizes those inputs. A
**verified result** is a named customer, a result, and its timeframe from the context or the user's answers. A
**benchmark** needs a source in the context or from the user. Never invent either. A template that says `your size`
also needs the company size of its customer (or, for a benchmark, of the companies it covers) and of the audience,
from the context, the audience, or the user's answers, and the two must be comparable. Never assume a size.

Derived slots don't need their exact wording supplied, but their source must be known: what the company does and the
outcome it delivers for offer-derived slots, and the audience for audience-derived ones. Write them yourself:

- From the offer: `<what we do>`, `<outcome>`, `<topic>`, `<area>`, `<offer>`, and short subject phrasings of them.
- From the audience: `<customer type>` and `<ideal customer>`.
- From the benchmark: `<metric>` and `<worse than benchmark>`.
- `<colleague title>`: the role most likely to own the topic at the lead's company.
- `<next quarter>`: the calendar quarter after the current one.

Optional parts: drop them when their facts are missing, and keep the rest of the template.

- T1: `<without risk>`.
- T10: `, most recently <result> for <customer>`.
- T14: `<customer> saw <result>.`, and `or <colleague name>` (then write “Let me know who handles”).

## Selection

Pick each slot in order, taking the first eligible option. When several facts can fill one slot, use them in the
order they appear in the context, then in the user's answers.

| Slot                | Options, in order                                                                                    | If none is eligible |
| ------------------- | ---------------------------------------------------------------------------------------------------- | ------------------- |
| Email 1, baseline   | T2, T1                                                                                               | Ask for the offer   |
| Email 1, challenger | None if the user wants one variant. Otherwise T3, T5, T8, T6, T4, T7, T9, T1, skipping the baseline. | No challenger       |
| Email 2             | T12, T11, T10                                                                                        | Ask for the offer   |
| Email 3             | T13, T14                                                                                             | Ask for the offer   |

Cadence: email 1 on day 0, email 2 on day 3 as a reply in the same thread, email 3 on day 7 as a new thread.

## First emails

### T1 The clear offer

**Needs:** an outcome, how fast, and the ideal customer.

```text
Subject: <outcome in 2-3 words>

Hey {{lead:<firstNameFieldId>|First name}},

If we could help you <outcome> <how fast> with <ideal customer> <without risk>, would that be useful to you?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T2 Straight down the middle

**Needs:** a lead field that supports a fact about the lead, and a verified result.

```text
Subject: <topic>

Hey {{lead:<firstNameFieldId>|First name}},

<lead fact snippet>

We <what we do> for <customer type>. <customer> saw <result> in <time>.

Could we talk some time about <topic>?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T3 Bottom line up front

**Needs:** a verified result.

```text
Subject: <result in a few words>

Hey {{lead:<firstNameFieldId>|First name}},

We helped <customer type> <outcome>.

Most recently <customer> saw <result> in <time>.

Could we find fifteen minutes to walk through how we did it and whether it fits {{lead:<companyFieldId>|Company}}?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T4 The pointed question

**Needs:** a pain common to the audience, and a verified result from a customer the context shows had that pain. Ask
whether their current setup is good enough, never whether they have one.

```text
Subject: <pain in a few words>

Hey {{lead:<firstNameFieldId>|First name}},

Is <area> handled the way you want it at {{lead:<companyFieldId>|Company}}, or is something still missing?

<customer> had the same gap and saw <result> after changing it.

Could we talk some time about what that would look like for you?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T5 Benchmark gut check

**Needs:** a benchmark the user can source, and known, comparable company sizes.

```text
Subject: <metric>

Hey {{lead:<firstNameFieldId>|First name}},

We see <customer type> your size average <benchmark> <metric>. Is that within your range?

If it is <worse than benchmark>, we might be able to help you <outcome>.

Could we talk some time about your numbers?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T6 Two things made me send this

**Needs:** a lead field that supports a checkable fact about the lead, two named customers with a verified result each,
and one of those results for the case study.

```text
Subject: two things

Hey {{lead:<firstNameFieldId>|First name}},

2 things made me send this:

1. <lead fact snippet, phrased as "<fact>, so maybe <what that means for their workload>?">
2. Usually, <why that is hard> and we help <customer type> <what we do>.

We've helped companies like <customer 1>, <customer 2> and <customer type> do the same.

Could we talk some time about <topic>?

{{sender.senderSignature}}
<one-sentence case study: who we worked with, what we did, what it produced>
{{unsubscribe}}
```

### T7 Permission, not explanation

**Needs:** a verified result and the cost it avoided.

```text
Subject: <surprising result>

Hey {{lead:<firstNameFieldId>|First name}},

Not sure it is a fit, but we helped <customer type> <result> without <expected cost>.

Could we find fifteen minutes for me to explain how, or is there someone better I should speak with?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T8 Only worth replying if

**Needs:** two qualifiers that define the ideal customer, and a verified result.

```text
Subject: only if <condition 1>

Hey {{lead:<firstNameFieldId>|First name}},

This is only worth a reply if <condition 1> and <condition 2>.

If both are true, <what we do>, and <customer> saw <result>.

Could we show you how we did it?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T9 The whole message in the subject

**Needs:** a verified result.

```text
Subject: could we talk about <outcome in a few words>?

Hey {{lead:<firstNameFieldId>|First name}},

Exactly what it says in the subject line.

<customer> saw <result>, and we can help {{lead:<companyFieldId>|Company}} do the same.

Could we talk some time about it?

{{sender.senderSignature}}
{{unsubscribe}}
```

## Email 2 (reply in thread, no subject)

### T10 Reply 1, 2 or 3

**Needs:** what we do and the customer type.

```text
Hey {{lead:<firstNameFieldId>|First name}},

You can reply with just one number.

We <what we do> for <customer type>, most recently <result> for <customer>.

1. Interesting, send me times
2. Not me, it is <colleague title>
3. Not this quarter, try me in <next quarter>

{{sender.senderSignature}}
{{unsubscribe}}
```

### T11 Quick case study

**Needs:** a verified result that email 1 does not use, and known, comparable company sizes.

```text
Hey {{lead:<firstNameFieldId>|First name}},

<customer>, a <customer type> your size, saw <result> in <time>.

Could I show you how they did it?

{{sender.senderSignature}}
{{unsubscribe}}
```

### T12 Loom pitch

**Needs:** a verified result, known, comparable company sizes, and the user's offer to record the Loom. Send the link
only after the lead says yes.

```text
Hey {{lead:<firstNameFieldId>|First name}},

<customer>, a <customer type> your size, saw <result> in <time>.

Could I record a 3 minute Loom showing how they did it for {{lead:<companyFieldId>|Company}}?

{{sender.senderSignature}}
{{unsubscribe}}
```

## Email 3 (new thread)

### T13 Next time you're driving

**Needs:** buyers for whom phone calls are normal. Never include their phone number.

```text
Subject: next time you're driving

Hey {{lead:<firstNameFieldId>|First name}},

I know everyone asks for 30 minutes on your calendar. Could I call you for 5 the next time you are driving instead?

We would both know quickly whether <offer> fits {{lead:<companyFieldId>|Company}}, and we skip the demo.

If that works, send me a number and a rough time.

{{sender.senderSignature}}
{{unsubscribe}}
```

### T14 Right person

**Needs:** what we do, the customer type, and the topic.

```text
Subject: who owns <topic>

Hey {{lead:<firstNameFieldId>|First name}},

Would this be something you're in charge of or <colleague name>?

We <what we do> for <customer type>. <customer> saw <result>.

Let me know which of you handles <topic> at {{lead:<companyFieldId>|Company}} and I will send the details to them.

{{sender.senderSignature}}
{{unsubscribe}}
```
