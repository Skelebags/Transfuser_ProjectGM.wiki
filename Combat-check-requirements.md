Code requirements:

Check at start of turn:

Damage-over-time effects: Calculation is as follows:

For each effect: Total damage / total duration
Add all per-turn damage values together.
Apply total damage.
Reduce effective duration of all duration effects by 1.
Cleanup effects with duration 0.

Check start-of-turn effects.

Check end of turn: End of creatures turn.
Check on attacked: attacker checks attacked creature for responses.
Check on attacking: attacker effects trigger
Check on damage taken: does not trigger on hit if evasion or another effect negates the incoming damage.
Check on damage dealt: Event triggers on a creature if the creature deals damage.
Check on death: Informs all entities that a creature has died. Functions can respond to this.

