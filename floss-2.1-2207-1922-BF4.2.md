[Pyrodrone Floss2.1](https://pyrodrone.com/collections/5-inch-frames/products/hyperlite-flossv21-5-inch-race-frame "frame") hybrid<br>
[Hyperlite 2207 1922kv](https://pyrodrone.com/collections/motors/2207+hyperlite "motors")<br>[PyrodroneF4 v1](https://pyrodrone.com/collections/flight-controllers/products/hyperlite-f4-osd-v2-with-vtx-pit-mode)<br>
[HGLRC FD435](https://www.hglrc.com/products/hglrc-fd435-stack-20x20-3-6s-fd-f4-mini-fc-35a-bl32-4in1-esc)<br>
[HGLRC XJB TX-20 v2](https://www.hglrc.com/products/hglrc-xjb-tx20-v2-mini-5-8g-48ch-pit-25mw-100mw-200mw-350mw-switchable-vtx-raceband-for-rc-drone)<br>
[PyroDrone 1250mah 6s packs](https://pyrodrone.com/collections/race-packs2/products/pyro-drone-graphene-1250mah-6s-22-2v-75c-by-who-cares "6s packs")<br>
HQ 50x45x3v1s<br>
<br>![](https://user-images.githubusercontent.com/32611783/82408810-1e7ac680-9a08-11ea-9108-5171bdc630f0.JPG)<br>![](https://user-images.githubusercontent.com/32611783/82408954-63066200-9a08-11ea-9ed3-8ed782690734.jpg)<br>![](https://user-images.githubusercontent.com/32611783/82409012-85987b00-9a08-11ea-8c20-d57da3454f7e.JPG)

### diff all
```
# Betaflight / OMNIBUSF4V6 (OBV6) 4.2.0 May 17 2020 / 12:53:41 (c39a4384d) MSP API: 1.43

# start the command batch
batch start

# reset configuration to default settings
defaults nosave

board_name OMNIBUSF4V6
mcu_id 00480054424d501020323654
signature 

# name: CUDA KEER

# resources
resource SERIAL_TX 1 NONE
resource SERIAL_TX 11 A09

# feature
feature -AIRMODE
feature SOFTSERIAL
feature TELEMETRY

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
serial 1 8192 115200 57600 0 115200
serial 30 32 115200 57600 0 115200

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
vtxtable powerlevels 4
vtxtable powervalues 25 100 200 350
vtxtable powerlabels 25 100 200 350

# master
set gyro_lowpass2_hz = 0
set gyro_calib_noise_limit = 96
set dyn_notch_width_percent = 0
set dyn_notch_q = 200
set dyn_notch_min_hz = 120
set dyn_notch_max_hz = 550
set dyn_lpf_gyro_min_hz = 225
set dyn_lpf_gyro_max_hz = 550
set acc_calibration = -14,3,95,1
set mag_hardware = NONE
set baro_hardware = NONE
set min_check = 1020
set max_check = 1990
set serialrx_provider = SBUS
set blackbox_p_ratio = 64
set blackbox_device = NONE
set dshot_idle_value = 500
set dshot_bidir = ON
set dshot_bitbang = OFF
set use_unsynced_pwm = OFF
set motor_pwm_protocol = DSHOT600
set failsafe_delay = 2
set vbat_max_cell_voltage = 422
set vbat_min_cell_voltage = 320
set vbat_warning_cell_voltage = 340
set vbat_scale = 109
set ibata_scale = 179
set beeper_dshot_beacon_tone = 3
set yaw_motors_reversed = ON
set small_angle = 178
set osd_core_temp_alarm = 105
set osd_vbat_pos = 407
set osd_tim_2_pos = 6529
set osd_g_force_pos = 26
set osd_throttle_pos = 2049
set osd_vtx_channel_pos = 2069
set osd_crosshairs_pos = 4301
set osd_motor_diag_pos = 288
set osd_craft_name_pos = 6154
set osd_debug_pos = 34
set osd_avg_cell_voltage_pos = 6551
set osd_flip_arrow_pos = 2446
set osd_core_temp_pos = 33
set osd_log_status_pos = 4461
set osd_stat_rtc_date_time = ON
set osd_stat_tim_1 = ON
set osd_stat_max_spd = OFF
set osd_stat_battery = ON
set osd_stat_min_rssi = OFF
set osd_stat_max_curr = OFF
set osd_stat_used_mah = OFF
set osd_stat_bbox = OFF
set osd_stat_bb_no = OFF
set debug_mode = GYRO_SCALED
set cpu_overclock = 192MHZ
set scheduler_optimize_rate = ON
set vtx_band = 4
set vtx_channel = 2
set vtx_power = 3
set vtx_low_power_disarm = ON
set vtx_freq = 5760
set vcd_video_system = NTSC
set name = CUDA KEER

profile 0

# profile 0
set dyn_lpf_dterm_min_hz = 80
set dyn_lpf_dterm_max_hz = 150
set vbat_pid_gain = ON
set anti_gravity_gain = 8000
set iterm_relax_cutoff = 35
set throttle_boost = 35
set throttle_boost_cutoff = 50
set p_pitch = 45
set d_pitch = 36
set f_pitch = 120
set d_roll = 34
set f_roll = 120
set p_yaw = 30
set f_yaw = 100
set angle_level_strength = 100
set level_limit = 60
set d_min_roll = 21
set d_min_pitch = 23
set d_min_boost_gain = 25
set d_min_advance = 0
set launch_control_mode = PITCHONLY
set launch_trigger_allow_reset = OFF
set launch_angle_limit = 58
set launch_control_gain = 45
set ff_spike_limit = 100
set ff_smooth_factor = 20
set ff_boost = 25
set idle_min_rpm = 20

profile 1

profile 2

# restore original profile selection
profile 0

rateprofile 0

# rateprofile 0
set rateprofile_name = race
set rates_type = ACTUAL
set roll_rc_rate = 23
set pitch_rc_rate = 25
set yaw_rc_rate = 30
set roll_expo = 25
set pitch_expo = 25
set yaw_expo = 25
set roll_srate = 55
set pitch_srate = 57
set yaw_srate = 60
set tpa_rate = 75
set throttle_limit_type = CLIP
set throttle_limit_percent = 92

rateprofile 1

# rateprofile 1
set rateprofile_name = debug
set roll_expo = 15
set pitch_expo = 15
set yaw_expo = 20
set roll_srate = 75
set pitch_srate = 75
set yaw_srate = 75
set tpa_rate = 70
set tpa_breakpoint = 1400
set throttle_limit_type = CLIP
set throttle_limit_percent = 92

rateprofile 2

# rateprofile 2
set tpa_rate = 0

rateprofile 3

rateprofile 4

rateprofile 5

# restore original rateprofile selection
rateprofile 0
