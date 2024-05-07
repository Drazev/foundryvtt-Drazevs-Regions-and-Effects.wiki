# Hooks

> [!IMPORTANT]
> All of the following hooks take the prefix `drazevs-regional-effects.hook_type.hook_name`. As an example if you have an `events` type hook named `trigger` then the hook is `drazevs-regional-effects.events.trigger`

> [!IMPORTANT]
> The DRE API requires you to register with DRE and be a valid and active module. If you do not register with DRE then any mutator functions passed to you from hook calls will be rejected and result in an error. Registration is used for logging which modules requested what change and blame modules that cause a workflow to fail.

## Event Hooks



Event hooks allow modules to listen for regional events sourced and triggered by this module. Each phase of the DRE workflow first completes the DRE-related tasks, then invites other modules to 

> [!IMPORTANT]
> Some event hooks will provide mutator functions as arguments that allow subscribing modules to suggest changes. NEVER block and wait for a result for these functions in a callback or it will create a deadlock because the callback function will be waiting for your callback to return successfully while your callback function waits for the mutator function to return which will never happen. Mutator functions are handled only after the hook calls are complete because they will collect all suggested changes, validate them, and return results before triggering the next stage in the process.

```mermaid
graph TD;
    TargetingStage-->TargetingStage:TargetFiltering;
    TargetingStage:TargetFiltering-->TargetingStage:TargetResolution;
    TargetingStage:TargetResolution-->EffectAnimationStage;
    EffectAnimationStage-->ActiveEffectApplicationStage;
```

### Target Filter `drazevs-regional-effects.events.targetFilter`
<details>
<summary>
Notifies subscribers of the targeting stage of any DRE workflow. Passes mutator functions that allow modules to suggest changes asynchronously and returns a boolean result if successful. Callback functions using this hook are synchronous 
</summary><!-- Follow by an empty line for formatting to work-->

#### Parameters
<div>
1. targetList
<p>

```javascript
    targetList: UUID[]
```
A copy of the workflows initial target list.
</p>
</div>
<div>
2. :arrow_forward: Add
<p>

```javascript
    async function add(targetList: UUID[]) -> boolean
```
Suggests new targets to add to the workflow. These will be evaluated when all hook calls have responded and return true if ALL targets in the list were successfully added.
</p>
</div>
<div>
3. :arrow_forward: Remove
<p>

```javascript
    async function remove(targets : UUID[]) -> boolean
```
Suggests targets to remove from the workflow. These will be evaluated when all hook calls have responded and return true if ALL targets in the list were successfully removed.
</p>
</div>