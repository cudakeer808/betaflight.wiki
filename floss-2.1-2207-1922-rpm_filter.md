[Pyrodrone Floss2.1](https://pyrodrone.com/collections/5-inch-frames/products/hyperlite-flossv21-5-inch-race-frame "frame") with [6" arms](https://pyrodrone.com/collections/frame-parts/products/replacement-6-inch-5mm-arm-for-flosstyle "spare")<br>
[Hyperlite 2207 1922kv](https://pyrodrone.com/collections/motors/2207+hyperlite "motors")<br>[PyrodroneF4 v1](https://pyrodrone.com/collections/flight-controllers/products/hyperlite-f4-osd-v2-with-vtx-pit-mode)<br>
[Pyro32F3 4n1](https://pyrodrone.com/collections/electronic-speed-controllers/products/pyro32-45amp-4in1-by-pyrodrone "4n1 esc")<br>
[HGLRC XJB TX-20 v2](https://www.hglrc.com/products/hglrc-xjb-tx20-v2-mini-5-8g-48ch-pit-25mw-100mw-200mw-350mw-switchable-vtx-raceband-for-rc-drone)<br>
[PyroDrone 1250mah 6s packs](https://pyrodrone.com/collections/race-packs2/products/pyro-drone-graphene-1250mah-6s-22-2v-75c-by-who-cares "6s packs")<br>
HQ 50x45x3v1s<br>
<br>![](https://user-images.githubusercontent.com/32611783/60701202-af9b8a00-9e96-11e9-9e97-8cce0276d2b5.jpg)<br>![](https://user-images.githubusercontent.com/32611783/60701544-d4dcc800-9e97-11e9-91f5-3f3c14b97d78.jpg)

### diff all
```# version bf4_interp_ff_thumb_limit
# Betaflight / PYRODRONEF4 (PYRO) 4.0.0 Apr 12 2019 / 22:35:24 (ee3aef81b) MSP API: 1.41

# start the command batch
batch start

# reset configuration to default settings
defaults nosave

board_name PYRODRONEF4
manufacturer_id 
mcu_id 002300253436511838363236
signature 

# name
name CUDA KEER

# resources

# timer

# dma

# mixer

# servo

# servo mix


# feature
feature -AIRMODE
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
serial 2 64 115200 57600 0 115200
serial 4 8192 115200 57600 0 115200

# led

# color

# mode_color

# aux
aux 0 0 0 1800 2100 0 0
aux 1 1 1 1700 2100 0 0
aux 2 13 2 1300 1700 0 0
aux 3 28 0 900 1300 0 0
aux 4 35 2 1700 2100 0 0
aux 5 49 1 900 1300 0 0

# adjrange
adjrange 0 1 1 1400 1600 29 1 0 0

# rxrange

# vtx

# vtxtable
vtxtable bands 5
vtxtable channels 8
vtxtable band 1 BOSCAM_A A 5865 5845 5825 5805 5785 5765 5745 5725
vtxtable band 2 BOSCAM_B B 5733 5752 5771 5790 5809 5828 5847 5866
vtxtable band 3 BOSCAM_E E 5705 5685 5665 5645 5885 5905 5925 5945
vtxtable band 4 FATSHARK F 5740 5760 5780 5800 5820 5840 5860 5880
vtxtable band 5 RACEBAND R 5658 5695 5732 5769 5806 5843 5880 5917
vtxtable powerlevels 4
vtxtable powervalues  25 100 200 350
vtxtable powerlabels 25 100 200 350

# rxfail
rxfail 5 s 1900

# display_name

# master
set gyro_sync_denom = 2
set gyro_calib_noise_limit = 96
set yaw_spin_threshold = 600
set dyn_notch_width_percent = 3
set dyn_notch_q = 200
set dyn_notch_min_hz = 120
set dyn_lpf_gyro_max_hz = 575
set min_check = 1020
set max_check = 1990
set rc_interp = MANUAL
set rc_smoothing_derivative_hz = 240
set rc_smoothing_derivative_type = PT1
set serialrx_provider = FPORT
set blackbox_device = NONE
set dshot_idle_value = 400
set dshot_bidir = ON
set motor_pwm_protocol = DSHOT600
set failsafe_delay = 2
set align_board_roll = 180
set bat_capacity = 1250
set vbat_max_cell_voltage = 435
set vbat_min_cell_voltage = 320
set current_meter = ADC
set ibata_scale = 260
set beeper_dshot_beacon_tone = 3
set yaw_motors_reversed = ON
set small_angle = 178
set pid_process_denom = 1
set transient_throttle_limit = 10
set osd_units = IMPERIAL
set osd_warn_core_temp = OFF
set osd_vbat_pos = 407
set osd_tim_2_pos = 6529
set osd_g_force_pos = 26
set osd_throttle_pos = 2049
set osd_vtx_channel_pos = 2072
set osd_motor_diag_pos = 288
set osd_craft_name_pos = 6154
set osd_debug_pos = 4130
set osd_avg_cell_voltage_pos = 6551
set osd_flip_arrow_pos = 2446
set osd_log_status_pos = 4461
set osd_stat_tim_1 = ON
set osd_stat_max_spd = OFF
set osd_stat_battery = ON
set osd_stat_min_rssi = OFF
set osd_stat_max_curr = OFF
set osd_stat_used_mah = OFF
set osd_stat_bbox = OFF
set osd_stat_bb_no = OFF
set osd_stat_max_esc_rpm = ON
set osd_stat_max_fft = ON
set scheduler_optimize_rate = ON
set vtx_channel = 2
set vtx_power = 3
set vtx_low_power_disarm = ON
set vtx_freq = 5760
set vcd_video_system = NTSC

# profile
profile 0

set dyn_lpf_dterm_min_hz = 120
set dyn_lpf_dterm_max_hz = 240
set dterm_lowpass2_hz = 0
set vbat_pid_gain = ON
set iterm_relax_cutoff = 35
set iterm_limit = 500
set pidsum_limit_yaw = 500
set throttle_boost = 35
set throttle_boost_cutoff = 50
set p_pitch = 40
set i_pitch = 88
set d_pitch = 32
set f_pitch = 150
set p_roll = 36
set i_roll = 82
set d_roll = 28
set f_roll = 150
set p_yaw = 25
set i_yaw = 120
set angle_level_strength = 100
set level_limit = 60
set d_min_roll = 18
set d_min_pitch = 20
set d_min_advance = 0
set launch_control_mode = PITCHONLY
set launch_trigger_allow_reset = OFF
set launch_trigger_throttle_percent = 25
set launch_angle_limit = 58
set launch_control_gain = 45
set ff_from_interpolated_sp = ON
set ff_max_rate = 500
set ff_min_spread = 18
set ff_thumb_limit = 150

# profile
profile 1


# profile
profile 2


# restore original profile selection
profile 0

# rateprofile
rateprofile 0

set roll_rc_rate = 115
set pitch_rc_rate = 125
set yaw_rc_rate = 135
set roll_srate = 54
set pitch_srate = 50
set yaw_srate = 46
set tpa_rate = 75
set tpa_breakpoint = 1750

# rateprofile
rateprofile 1

set roll_rc_rate = 115
set pitch_rc_rate = 125
set yaw_rc_rate = 135
set roll_expo = 15
set pitch_expo = 15
set yaw_expo = 20
set roll_srate = 77
set pitch_srate = 75
set yaw_srate = 73

# rateprofile
rateprofile 2


# rateprofile
rateprofile 3


# rateprofile
rateprofile 4


# rateprofile
rateprofile 5


# restore original rateprofile selection
rateprofile 0