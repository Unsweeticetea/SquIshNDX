# SquIshNDX
Printing really soft TPU on a Prusa INDX printer

I was encountering an issue where my Siraya Flex Air TPU was falling out of my nozzle when docking it, either leading to a jam or the filament falling all the way back into the PTFE.

This is V1 of my before tool change gcode. Right now it leaves a pretty substantial string at the front of the printer after each docking cycle of the flex filament. The G0 X108 Y0 move is in front of tool 4, which is my tool with the TPU, is recommend changing that to match whichever tool you're docking at.

When the tool is changed, it waits in front of the dock position with the fans turned up until it's cooled, presses the still soft filament down a bit so it's seated in the nozzle, and then drops off the tool.

`{if not (layer_num < 0 )}
  {
  local park_retract_outgoing = retract_toolchange;
  local park_retract_incoming = retract_toolchange;
  local speed_tc = min(travel_speed, 350.0) * 60;
  local deretract_length = 1.0 * retract_toolchange + retract_length[next_extruder];
  local target_temp = temperature[next_extruder];
  local eject_temp = max(160,target_temp - 60);
  local filament_area = 3.14 * filament_diameter[next_extruder] * filament_diameter[next_extruder] / 4.0;
  local purge_mm = max(3.0, filament_minimal_purge_on_wipe_tower[next_extruder] * 1.0 / filament_area);
  local purge_speed_fast = 60.0 * min(6,max(1.5,0.6*filament_max_volumetric_speed[next_extruder]/filament_area));
  local purge_speed_slow = 60.0 * min(3,max(1.5,0.3*filament_max_volumetric_speed[next_extruder]/filament_area));
  local tc_retract_speed = 60.0 * min(30,max(10,retract_speed[current_extruder]));
  local tc_deretract_speed = 60.0 * min(20,max(5,deretract_speed[next_extruder]));
  }

  {if filament_minimal_purge_on_wipe_tower[next_extruder] == 0}
    {purge_mm = 5.0}
  {endif}

  {if filament_flush_volume[next_extruder] > 0}
    {purge_mm = max(3.0, filament_flush_volume[next_extruder] / filament_area)}
  {endif}

  {if filament_flush_speed[next_extruder] > 0}
    {purge_speed_fast = 60.0 * min(10,max(1,filament_flush_speed[next_extruder]))}
    {purge_speed_slow = 60.0 * min(10,max(1,filament_flush_speed[next_extruder] / 2))}
  {endif}

  {if previous_extruder >= 0 && filament_type[previous_extruder]=="FLEX"}
    {tc_retract_speed = 60*10}
    {park_retract_outgoing = 0}
  {endif}

  {if filament_type[next_extruder]=="FLEX"}
    {tc_deretract_speed = 60*8}
    {park_retract_incoming = 0}
	{deretract_length = deretract_length + 0.4}
  {endif}

  {if !is_nil(filament_retract_length_toolchange[next_extruder])}
    {deretract_length = park_retract_incoming + filament_retract_length_toolchange[next_extruder]}
  {endif}

  {if tool_init[next_extruder] == 0}
    {deretract_length = 1.6}
  {endif}

  {if layer_z <= (first_layer_height + 0.0001)}
    {target_temp = first_layer_temperature[next_extruder]}
  {endif}

  ; Change Tool[previous_extruder] -> Tool[next_extruder] (layer [layer_num])
  M83

  {if retract_length_toolchange[current_extruder] == 0}
    G1 E-{retract_length[current_extruder]} F{retract_speed[current_extruder] * 60}
  {endif}

  G1 F{speed_tc}
  M204 S7000

  {if previous_extruder >= 0 && filament_type[previous_extruder] == "FLEX"}
  ; Move clear of part before cooling outgoing FLEX tool
  G0 Z{layer_z + 1.2} F{speed_tc}
  G0 X108 Y0 F{speed_tc} ; adjust to a safe open spot on your bed away from the part/tower
  G1 E0.5 F360 ; +0.5 mm at 6 mm/s to keep tip seated in nozzle
  M106 S255 ; 100% part fan to chill induction nozzle rapidly
  M106 P2 S255; 100% dock fan to chill induction nozzle rapidly
  M109 R140 T{previous_extruder} ; Wait for outgoing FLEX nozzle to cool to 140C
  G1 E0.25 F360 ; +0.25 mm at 6 mm/s to keep tip seated in nozzle
  M106 S0 ; Turn part fan off before parking
  M106 P2 S0 ; Turn dock fan off before parking
  {endif}

  ;EXCLUDE_E_START
  G27 W3 Z{travel_max_lift[current_extruder]} P2 R{park_retract_outgoing} V{tc_retract_speed/60} A{travel_slope[current_extruder]}
  ;EXCLUDE_E_END
  P0 S1 L0 D0


  T{next_extruder} S1 L0 D0

  M104 S{eject_temp+15}

  G12 S90 ; enter cleaner

  G0 Z{layer_z + 0.8} ; Lift

  M109 C{eject_temp} ; Skip residency

  M104 S{target_temp + 5}

  {if ((wipe_tower == false) or (tool_init[next_extruder] == 0))}
  ;-------Purge Station specific Gcode Start-----

    {if tool_init[next_extruder] == 1}
      ;EXCLUDE_E_START
      G1 E1.6 F{20 * 60} ; Final lock tool
      ;EXCLUDE_E_END
    {endif}

    G12 S30 ; eject poop

    M106 S{255 / 100 * max_fan_speed[next_extruder]}

    M906 P1 ; Set extruder current

    M109 C{target_temp}
    M104 S{target_temp}

    {if tool_init[next_extruder] == 1}
      ;EXCLUDE_E_START
      G1 E{park_retract_incoming} F{tc_deretract_speed} ; Restore filament retracted by G27 R on park
      ;EXCLUDE_E_END
      G1 E{deretract_length - park_retract_incoming} F{tc_deretract_speed}
    {else}
      G1 E{deretract_length} F{tc_deretract_speed}
    {endif}

    G91 ; use relative coordinates
    M83 ; extruder relative mode
    M572 S0.0 ; Disable PressureAdvance

    ;FLUSH_START
  {if nozzle_diameter[next_extruder] != 0.8}
    {if nozzle_diameter[next_extruder] == 0.25}
    G1 Y0.2 F1200
    {elsif nozzle_diameter[next_extruder] == 0.6}
    G1 Y-0.1 F1200
    {else}
    {endif}
    G1 X-0.2  E0                  F1200
    G1 X0.40  E{0.15 * purge_mm}  F{0.40 / (0.15 * purge_mm) * purge_speed_slow}
    G1 Y-1.20 E{0.35 * purge_mm}  F{1.20 / (0.35 * purge_mm) * purge_speed_fast}
    G1 X-0.4  E{0.20 * purge_mm}  F{0.40 / (0.20 * purge_mm) * purge_speed_fast}
    G1 Y1.20  E{0.25 * purge_mm}  F{1.20 / (0.25 * purge_mm) * purge_speed_fast}
    G1 X0.20  E{0.05 * purge_mm}  F{0.20 / (0.05 * purge_mm) * purge_speed_fast}
  {else}
    G1 Y-0.3 F1200
    G1 X0  E0                  F1200
    G1 X0  E{0.25 * purge_mm}  F{0.40 / (0.15 * purge_mm) * purge_speed_slow}
    G1 Y-1.20 E{0.40 * purge_mm}  F{1.20 / (0.40 * purge_mm) * purge_speed_fast}
    G1 Y1.20  E{0.35 * purge_mm}  F{1.20 / (0.35 * purge_mm) * purge_speed_fast}
  {endif}
    ;FLUSH_END

    M400
    M906 P0 ; Revert extruder current

    ; RETRACT AFTER TOOLCHANGE START
    G1 Y0 E-{retract_length[next_extruder]} F{retract_speed[next_extruder] * 60}

    {e_retracted[next_extruder] = retract_length[next_extruder] + retract_restart_extra_toolchange[next_extruder]}
    ; RETRACT AFTER TOOLCHANGE END

    G1 Y5 F{speed_tc}

  ;-------Purge Station specific Gcode End-----




  {else}
  ;-------Wipe Tower specific Gcode Start-----

    ;EXCLUDE_E_START
    G1 E2.0 F{retract_speed[current_extruder] * 60}
    ;EXCLUDE_E_END

    G750 Y85 F21000 A
    G750 Y93 F21000 A
    G750 Y82 F21000 A
    G750 Y98.5 F21000 A
    G750 Y75 F21000 A
    G750 Y98.5 F21000 A

    M109 C{target_temp}
    M104 S{target_temp}

    ;EXCLUDE_E_START
    G1 E{park_retract_incoming-2.0} F{tc_deretract_speed} ; Restore filament retracted by G27 R on park
    ;EXCLUDE_E_END
    G1 E{deretract_length-park_retract_incoming-retract_length[next_extruder]+1.2} F{tc_deretract_speed}
    {e_retracted[next_extruder] = retract_length[next_extruder]}
    G1 F{speed_tc} ;revert travel speed

  ;-------Wipe Tower specific Gcode End-----
  {endif}

  {tool_init[next_extruder] = 1}

  G90 ; use absolute coordinates
  M83 ; extruder relative mode
  G12 S91 ; Exit cleaning station
  G0 Z{layer_z + 1.0} ; Lift
  G4 S0
{else}
  T{next_extruder} S1 L0 D0
{endif}`