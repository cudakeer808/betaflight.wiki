[Massive Droner](https://pyrodrone.com/collections/5-inch-frames/products/raging-droner-5r-frame)<br>[T-motor F60 Pro II](https://www.miniquadtestbench.com/t-motor-f60-proii-1750kv.html)<br>Heli-Nation Talon F4 v1<br>Heli-Nation Talon Gigawatt v1 35A 20x20 4n1 esc<br>TBS Unify Race v1

## diff all from [1751_ffboost](https://github.com/cudakeer808/betaflight/commits/1751_ffboost) branch
```
# Betaflight / CLRACINGF4 (CLR4) 4.1.0 Jul 21 2019 / 07:16:14 (2bb6523ba) MSP API: 1.42

# start the command batch
batch start

# reset configuration to default settings
defaults nosave

board_name CLRACINGF4
mcu_id 003c0049594b501720393357
signature 

# name: MASSIVE D

# mixer
mmix 0  1.000 -0.844  0.890 -1.000
mmix 1  1.000 -1.000 -0.890  1.000
mmix 2  1.000  0.844  0.890  1.000
mmix 3  1.000  1.000 -0.890 -1.000

# feature
feature -AIRMODE

# beeper
beeper -GYRO_CALIBRATED
beeper -RX_LOST
beeper -RX_LOST_LANDING
beeper -DISARMING
beeper -ARMING
beeper -ARMING_GPS_FIX
beeper -BAT_CRIT_LOW
beeper -BAT_LOW
beeper -GPS_STATUS
beeper -RX_SET
beeper -ACC_CALIBRATION
beeper -ACC_CALIBRATION_FAIL
beeper -READY_BEEP
beeper -DISARM_REPEAT
beeper -ARMED
beeper -SYSTEM_INIT
beeper -ON_USB
beeper -BLACKBOX_ERASE
beeper -CRASH_FLIP
beeper -CAM_CONNECTION_OPEN
beeper -CAM_CONNECTION_CLOSE
beeper -RC_SMOOTHING_INIT_FAIL

# beacon
beacon RX_SET

# map
map TAER1234

# serial
serial 0 64 115200 57600 0 115200
serial 3 2048 115200 57600 0 115200

# aux
aux 0 0 0 1700 2100 0 0
aux 1 13 2 1300 1700 0 0
aux 2 28 1 900 1700 0 0
aux 3 35 2 1700 2100 0 0
aux 4 49 1 900 1300 0 0

# vtxtable
vtxtable bands 5
vtxtable channels 8
vtxtable band 1 BOSCAM_A A CUSTOM  5865 5845 5825 5805 5785 5765 5745 5725
vtxtable band 2 BOSCAM_B B CUSTOM  5733 5752 5771 5790 5809 5828 5847 5866
vtxtable band 3 BOSCAM_E E CUSTOM  5705 5685 5665 5645 5885 5905 5925 5945
vtxtable band 4 FATSHARK F CUSTOM  5740 5760 5780 5800 5820 5840 5860 5880
vtxtable band 5 RACEBAND R CUSTOM  5658 5695 5732 5769 5806 5843 5880 5917
vtxtable powerlevels 2
vtxtable powervalues  25 200
vtxtable powerlabels 25 200

# master
set gyro_lowpass_type = BIQUAD
set gyro_lowpass2_hz = 200
set yaw_spin_threshold = 600
set dyn_notch_range = MEDIUM
set dyn_notch_width_percent = 3
set dyn_notch_q = 150
set dyn_notch_min_hz = 120
set dyn_lpf_gyro_min_hz = 150
set dyn_lpf_gyro_max_hz = 625
set min_check = 1020
set max_check = 1995
set serialrx_provider = SBUS
set blackbox_device = NONE
set dshot_idle_value = 450
set motor_pwm_protocol = DSHOT1200
set failsafe_delay = 2
set bat_capacity = 1250
set vbat_max_cell_voltage = 422
set vbat_min_cell_voltage = 320
set current_meter = NONE
set vbat_scale = 112
set beeper_frequency = 0
set beeper_dshot_beacon_tone = 3
set yaw_motors_reversed = ON
set small_angle = 178
set deadband = 3
set yaw_deadband = 3
set transient_throttle_limit = 10
set osd_units = IMPERIAL
set osd_warn_arming_disable = OFF
set osd_warn_batt_warning = OFF
set osd_warn_visual_beeper = OFF
set osd_warn_esc_fail = OFF
set osd_warn_core_temp = OFF
set osd_warn_rc_smoothing = OFF
set osd_warn_no_gps_rescue = OFF
set osd_warn_gps_rescue_disabled = OFF
set osd_vbat_pos = 407
set osd_rssi_pos = 128
set osd_tim_2_pos = 6529
set osd_flymode_pos = 154
set osd_g_force_pos = 26
set osd_throttle_pos = 2049
set osd_vtx_channel_pos = 2072
set osd_crosshairs_pos = 4301
set osd_current_pos = 384
set osd_motor_diag_pos = 288
set osd_craft_name_pos = 6154
set osd_debug_pos = 34
set osd_avg_cell_voltage_pos = 6551
set osd_flip_arrow_pos = 2446
set osd_log_status_pos = 4461
set osd_stat_tim_1 = ON
set osd_stat_max_spd = OFF
set osd_stat_endbatt = ON
set osd_stat_battery = ON
set osd_stat_min_rssi = OFF
set osd_stat_max_curr = OFF
set osd_stat_used_mah = OFF
set osd_stat_bbox = OFF
set osd_stat_bb_no = OFF
set osd_stat_max_fft = ON
set vtx_band = 3
set vtx_channel = 2
set vtx_power = 2
set vtx_low_power_disarm = ON
set vtx_freq = 5685
set vcd_video_system = NTSC
set name = MASSIVE D

profile 0

# profile 0
set dyn_lpf_dterm_min_hz = 60
set dyn_lpf_dterm_max_hz = 140
set vbat_pid_gain = ON
set p_pitch = 31
set i_pitch = 75
set d_pitch = 25
set f_pitch = 125
set p_roll = 30
set i_roll = 72
set d_roll = 24
set f_roll = 120
set p_yaw = 25
set i_yaw = 120
set f_yaw = 0
set d_min_roll = 14
set d_min_pitch = 15
set d_min_boost_gain = 25
set d_min_advance = 0
set launch_control_mode = PITCHONLY
set launch_trigger_allow_reset = OFF
set launch_angle_limit = 58
set launch_control_gain = 50
set ff_from_interpolated_sp = ON
set ff_max_rate = 600
set ff_min_spread = 18
set ff_boost = 12

profile 1

profile 2

# restore original profile selection
profile 0

rateprofile 0

# rateprofile 0
set roll_rc_rate = 115
set pitch_rc_rate = 125
set yaw_rc_rate = 135
set roll_srate = 55
set pitch_srate = 51
set yaw_srate = 47
set tpa_rate = 65
set throttle_limit_type = CLIP
set throttle_limit_percent = 92

rateprofile 1

rateprofile 2

rateprofile 3

rateprofile 4

rateprofile 5

# restore original rateprofile selection
rateprofile 0

