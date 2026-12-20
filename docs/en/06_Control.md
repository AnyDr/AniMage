# Command and state management

[EN](../en/06_Control.md) | [RU](../ru/06_Control.md) | [DE](../de/06_Control.md)

Approved functional mode: each port may have its own scene or join a combined scene; mixed grouping is allowed. Changing one independent effect shall not restart others. Maintain a single authority for mutable control state and preserve the distinction between request, admission, execution and feedback from HoneyComb. Exact target addressing, grouping changes, allowed states and command catalogue are open. Do not interpret command admission as physical completion.

[AM-006 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/06_Control/Developing.md) | [Level III](../../Build_Development/06_Control/Developing.md)
