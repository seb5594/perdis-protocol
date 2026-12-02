# model

The portal-independent domain model both clients produce — see **[domain-model.md](domain-model.md)**.

The WebComm and AppComm parsers read very different inputs and must end up with the same shapes, so
everything downstream (sensors, cards, notifications, calendar) stays portal-agnostic. The field
names here are canonical; each client follows its own language conventions as long as the meaning
matches.
