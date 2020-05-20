[Hyperlite Toothfairy 3” race frame](https://pyrodrone.com/collections/3-inch-frames/products/hyperlite-tooth-fairy-3race-frame)<br>
[Emax RS1306b](https://pyrodrone.com/collections/motors/products/emax-rs1306-version-2-choose-kv)<br>
[HGLRC XJB TX-20 v2](https://www.hglrc.com/products/hglrc-xjb-tx20-v2-mini-5-8g-48ch-pit-25mw-100mw-200mw-350mw-switchable-vtx-raceband-for-rc-drone)<br>
<br>
<br>
![](https://user-images.githubusercontent.com/32611783/82410525-cb0a7780-9a0b-11ea-8459-53fb25dccb00.jpg)
<br>
![](https://user-images.githubusercontent.com/32611783/82410537-d1005880-9a0b-11ea-8338-a5e3437046a5.JPG)
<br>
![](https://user-images.githubusercontent.com/32611783/82410559-d9f12a00-9a0b-11ea-9a02-68220455ee35.JPG)
<br>
<br>
###diff all
```
# Betaflight / STM32F405 (S405) 4.2.0 May 13 2020 / 14:26:41 (6aeac3caa) MSP API: 1.43
# config: manufacturer_id: HGLR, board_name: HGLRCF405AS, version: 3a35e73b, date: 2019-09-30T05:46:12Z

# start the command batch
batch start

# reset configuration to default settings
defaults nosave

board_name HGLRCF405AS
manufacturer_id HGLR
mcu_id 003b001d424d500920373854
signature 

# name: CUDA KEER

# resources
resource PPM 1 NONE
resource PWM 1 NONE
resource SERIAL_TX 11 B14
resource ESCSERIAL 1 NONE

# feature
feature -RX_PARALLEL_PWM
feature -AIRMODE
feature RX_SERIAL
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
serial 0 64 115200 57600 0 115200
serial 2 8192 115200 57600 0 115200
serial 30 32 115200 57600 0 115200

# aux
aux 0 0 0 1700 2100 0 0
aux 1 13 2 1300 1700 0 0
aux 2 26 1 1300 1700 0 0
aux 3 28 1 900 1700 0 0
aux 4 35 2 1700 2100 0 0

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
set dyn_notch_width_percent = 0
set dyn_notch_q = 200
set dyn_notch_max_hz = 520
set dyn_lpf_gyro_min_hz = 220
set dyn_lpf_gyro_max_hz = 550
set acc_hardware = NONE
set acc_calibration = -90,70,-111,1
set mag_hardware = NONE
set baro_hardware = NONE
set min_check = 1010
set max_check = 1990
set rc_smoothing_auto_smoothness = 15
set serialrx_provider = SBUS
set blackbox_p_ratio = 64
set dshot_idle_value = 500
set dshot_bidir = ON
set motor_pwm_protocol = DSHOT600
set motor_poles = 12
set failsafe_delay = 2
set vbat_max_cell_voltage = 422
set vbat_min_cell_voltage = 320
set current_meter = NONE
set vbat_scale = 109
set beeper_dshot_beacon_tone = 3
set yaw_motors_reversed = ON
set small_angle = 178
set osd_units = IMPERIAL
set osd_warn_core_temp = OFF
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
set osd_log_status_pos = 4461
set osd_stat_rtc_date_time = ON
set osd_stat_tim_1 = ON
set osd_stat_max_spd = OFF
set osd_stat_battery = ON
set osd_stat_min_rssi = OFF
set osd_stat_max_curr = OFF
set osd_stat_used_mah = OFF
set osd_stat_max_fft = ON
set debug_mode = GYRO_SCALED
set vtx_band = 4
set vtx_channel = 2
set vtx_power = 3
set vtx_low_power_disarm = ON
set vtx_freq = 5760
set vcd_video_system = NTSC
set gyro_1_align_yaw = 1800
set name = CUDA KEER

profile 0

# profile 0
set dyn_lpf_dterm_max_hz = 150
set vbat_pid_gain = ON
set anti_gravity_gain = 6000
set iterm_relax_type = GYRO
set iterm_relax_cutoff = 11
set pidsum_limit = 600
set throttle_boost = 30
set throttle_boost_cutoff = 50
set p_pitch = 32
set i_pitch = 75
set d_pitch = 32
set f_pitch = 130
set p_roll = 30
set i_roll = 70
set d_roll = 30
set f_roll = 120
set p_yaw = 30
set i_yaw = 5
set d_yaw = 15
set f_yaw = 75
set use_integrated_yaw = ON
set d_min_roll = 18
set d_min_pitch = 20
set d_min_boost_gain = 25
set d_min_advance = 0
set ff_spike_limit = 80
set ff_smooth_factor = 25
set ff_boost = 25
set idle_min_rpm = 20

profile 1

profile 2

# restore original profile selection
profile 0

rateprofile 0

# rateprofile 0
set rates_type = ACTUAL
set roll_rc_rate = 20
set pitch_rc_rate = 22
set yaw_rc_rate = 30
set roll_expo = 60
set pitch_expo = 60
set yaw_expo = 60
set roll_srate = 85
set pitch_srate = 88
set yaw_srate = 80
set tpa_rate = 75

rateprofile 1

rateprofile 2

rateprofile 3

rateprofile 4

rateprofile 5

# restore original rateprofile selection
rateprofile 0
