# Ring Keypad Resync for Alarmo

A Home Assistant blueprint that updates the status indicator on a Ring Alarm Keypad v2 after Home Assistant starts or the keypad reconnects to Z-Wave JS. It works alongside an existing keypad automation that handles button presses and alarm state changes.

The blueprint waits for a reachable keypad and a stable Alarmo mode, then mirrors **Disarmed**, **Armed Home**, or **Armed Away**. It sends only a Z-Wave Indicator command. If the keypad stays offline or Alarmo stays in an unsupported mode for five minutes, the run ends.

## Install

1. In Home Assistant, open **Settings → Automations & scenes → Blueprints → Import Blueprint**. Paste the GitHub URL for [ring-keypad-resync.yaml](ring-keypad-resync.yaml). The blueprint uses Home Assistant 2024.10 or later.
2. Create an automation from the blueprint. Select your live **Alarmo control panel** and the **Node status** sensor belonging to your Ring Alarm Keypad v2. If the sensor is disabled, enable it in the keypad’s Z-Wave device page first.
3. Save the automation. Use one resync automation per keypad.

This blueprint uses the standard mapping from Alarmo’s Armed Home and Armed Away modes to the keypad’s Home and Away indicators.

## Verify the setup

While Alarmo is already disarmed, select **Run actions**, then open the automation trace. The final step should be **Z-Wave: Set a value**, and the keypad should report or show **Disarmed**. Check the next scheduled restart’s trace to confirm the automatic trigger ran.

The original automation’s manual disarmed run completed successfully and left Alarmo disarmed. The blueprint exposes the two entity choices as inputs for another installation.

The indicator mapping follows the [Ring Keypad V2 Advanced Blueprint](https://github.com/Ryckie/Ring-Keypad-V2-Advanced-Blueprint/blob/main/ring_keypad_v2_advanced.yaml). The update uses Home Assistant’s [Z-Wave Set a value action](https://www.home-assistant.io/actions/zwave_js.set_value/).
