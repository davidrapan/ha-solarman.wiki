_Change 'entity_ids' and 'device' in following automations accordingly_ 😉

# Time of Use
**Dependency**: [Energy Management](https://github.com/davidrapan/ha-energy), Solcast PV Forecast
```
alias: "Inverter: Time of Use"
description: >-
  Controls all Time of Use programs at once throughout the day based on the
  current electricity price and solar forecast
triggers:
  - trigger: state
    entity_id:
      - sensor.energy_management_battery
      - binary_sensor.energy_management_battery_charge_from_grid
      - sensor.energy_management_cost_rate
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - trigger: state
    entity_id:
      - binary_sensor.inverter_connection
    to: "on"
conditions:
  - condition: template
    value_template: >-
      {{ has_value('sensor.energy_management_battery') and
      has_value('binary_sensor.energy_management_battery_charge_from_grid') }}
  - condition: state
    entity_id: binary_sensor.inverter_connection
    state: "on"
actions:
  - sequence:
      - action: solarman.write_multiple_registers
        metadata: {}
        data:
          device: bd3eff81f9b0984e91f40426cba9c0e1
          address: 166
          values:
            - "{{ states('sensor.energy_management_battery') }}"
            - "{{ states('sensor.energy_management_battery') }}"
            - "{{ states('sensor.energy_management_battery') }}"
            - "{{ states('sensor.energy_management_battery') }}"
            - "{{ states('sensor.energy_management_battery') }}"
            - "{{ states('sensor.energy_management_battery') }}"
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
            - >-
              {{ 1 if
              is_state('binary_sensor.energy_management_battery_charge_from_grid',
              'on') else 0 }}
      - if:
          - condition: state
            entity_id: binary_sensor.energy_management_battery_charge_from_grid
            state: "on"
        then:
          - if:
              - condition: template
                value_template: >-
                  {{ states('number.inverter_battery_max_charging_current') !=
                  states('number.inverter_battery_grid_charging_current') }}
            then:
              - action: number.set_value
                metadata: {}
                data:
                  value: >-
                    {{ states('number.inverter_battery_grid_charging_current')
                    }}
                target:
                  entity_id: number.inverter_battery_max_charging_current
        else:
          - if:
              - condition: template
                value_template: >-
                  {{ states('number.inverter_battery_max_charging_current') !=
                  120 }}
            then:
              - action: number.set_value
                metadata: {}
                data:
                  value: "120"
                target:
                  entity_id: number.inverter_battery_max_charging_current
      - if:
          - condition: numeric_state
            entity_id: sensor.energy_management_compensation_rate
            below: 0
        then:
          - if:
              - condition: state
                entity_id: switch.inverter_export_surplus
                state: "on"
            then:
              - action: switch.turn_off
                metadata: {}
                data: {}
                target:
                  entity_id: switch.inverter_export_surplus
              - action: number.set_value
                metadata: {}
                data:
                  value: "120"
                target:
                  entity_id: number.inverter_zero_export_power
        else:
          - if:
              - condition: state
                entity_id: switch.inverter_export_surplus
                state: "off"
            then:
              - action: switch.turn_on
                metadata: {}
                data: {}
                target:
                  entity_id: switch.inverter_export_surplus
              - action: number.set_value
                metadata: {}
                data:
                  value: "20"
                target:
                  entity_id: number.inverter_zero_export_power
mode: single
max_exceeded: silent
```

# Grid Export Surplus
**Description**: Control energy surplus export according current spot price  
**Dependency**: Czech Energy Spot Prices
```
alias: Inverter Grid Export Surplus
description: Export Surplus when non negative spot price
trigger:
  - platform: template
    value_template: "{% if has_value('sensor.current_spot_electricity_price') %}true{% endif %}"
condition: []
action:
  - choose:
      - conditions:
          - condition: numeric_state
            entity_id: sensor.current_spot_electricity_price
            below: 0
          - condition: state
            entity_id: switch.inverter_grid_export_surplus
            state: "on"
        sequence:
          - service: switch.turn_off
            metadata: {}
            data: {}
            target:
              entity_id: switch.inverter_grid_export_surplus
      - conditions:
          - condition: numeric_state
            entity_id: sensor.current_spot_electricity_price
            above: 0
          - condition: state
            entity_id: switch.inverter_grid_export_surplus
            state: "off"
        sequence:
          - service: switch.turn_on
            metadata: {}
            data: {}
            target:
              entity_id: switch.inverter_grid_export_surplus
mode: single
```

# Time synchronization
```
alias: Inverter time synchronization
description: Set device's time to `now()`
trigger:
  - platform: time
    at: sensor.sun_next_dawn
  - event: start
    trigger: homeassistant
actions:
  - data:
      datetime: "{{ now() }}"
    target:
      entity_id: datetime.inverter_date_time
    action: datetime.set_value
mode: single
```

# PVOutput Uploader
```
alias: PVOutput Uploader
description: Uploads production data to PVOutput
trigger:
  - platform: time_pattern
    minutes: /5
action:
  - service: rest_command.pvoutput_upload
    data: {}
mode: single
```
**And configure [RESTful Command](https://www.home-assistant.io/integrations/rest_command/) in `configuration.yaml`:**
```
rest_command:
  pvoutput_upload:
    url: https://pvoutput.org/service/r2/addstatus.jsp
    method: post
    content_type: "application/x-www-form-urlencoded"
    headers:
       X-Pvoutput-Apikey: KEY
       X-Pvoutput-SystemId: ID
    payload: "d={{now().strftime('%Y%m%d')}}&t={{now().strftime('%H:%M')}}&c1=1&v1={{(states('sensor.inverter_total_production'))|float*1000|round(0)}}"
```
_Replace `KEY` and `ID` using yours. More 'bout the parameters [here](https://pvoutput.org/help/api_specification.html#id2)_