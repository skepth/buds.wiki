# Timers

> [!warning]
> Use this documentation with caution as it mainly applies to ESP32 microcontrollers.

ESP32 C3 Documentation is here: [link](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32/api-reference/peripherals/timer.html#).

The gist of how to configure a timer for ESP32 and use is is as follows:
1. Select the timer needed and initialize the Timer using Timer Configuration. Essentially call [timer_init()](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv410timer_init13timer_group_t11timer_idx_tPK14timer_config_t) with [timer_config_t](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv414timer_config_t). ([ref](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#timer-initialization))
2. Then you can control the timer by automatically starting it using [timer_init()](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv410timer_init13timer_group_t11timer_idx_tPK14timer_config_t) with [timer_config_t](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv414timer_config_t) or use [timer_start()](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv411timer_start13timer_group_t11timer_idx_t) if the timer configuration in the previous step has set the `counter_en = false`( [link](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv4N14timer_config_t10counter_enE)).
3. If you want to setup an [Alarm](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#alarms), you can either set in in the configuration step or by calling [timer_set_alarm](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv415timer_set_alarm13timer_group_t11timer_idx_t13timer_alarm_t). Note that if `auto_reload` is not set to `true` in the configuration step, then the alarm counter will only be triggered once and it will not reset automatically.
4. Now, if you want something to happen when these alarms get triggered, then you can set up ISR callbacks using [timer_isr_callback_add](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv422timer_isr_callback_add13timer_group_t11timer_idx_t11timer_isr_tPvi).
### Timer Config
> [!info]
> Most of these fields have enum values. Use [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv414timer_config_t) for reference.

- This is a struct(`esp_idf_svc::sys::timer_config_t`) that is used to define the timer properties for ESP32.
```rust
pub struct timer_config_t {
    pub alarm_en: u32,
    pub counter_en: u32,
    pub intr_type: u32,
    pub counter_dir: u32,
    pub auto_reload: u32,
    pub clk_src: u32,
    pub divider: u32,
}
```
- Related ESP32 documentation is [here](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#_CPPv414timer_config_t).
- Each of the field and their purpose are as follows:
	- `alarm_en`: Enable or Disable timer alarm.
	- `counter_en`:  Start or Pause the counter for timer.
	- `intr_type`: Interrupt types of the timer (interrupt of the timer or interrupt of the watchdog).
	- `counter_dir`: Counter directions (count ascending or descending).
	- `auto_reload`: Once the counter reaches the alarm value should it restart from 0 or do nothing (basically decides if it should run once or keep running).
	- `clk_src`: Select ESP32 clock source or an external clock source.
	- `divider`: Essentially the [prescaler](https://en.wikipedia.org/wiki/Prescaler) value commonly used in embedded systems. This value is a 16-bit number i.e. can be in between 2 to 65536.

### Timer Math
> [!info]
> This is the formulae to calculate the Timer Math:
> 
> $Divider = \frac{CLOCK-FREQUENCY}{FREQUENCY-NEEDED}$

> [!warning]
> This math mainly applies to ESP32 and the $CLOCK\_FREQUENCY$ is highly dependent on the type of ESP32 processor or the clock source that is being used here. For e.g. we know that for [ESP32c3](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32c3/api-reference/peripherals/timer.html#timer-initialization) the clock frequency is $80 MHz$

This section should summarize what clock frequencies are and how to use a `prescaler` value to achieve a desired operation frequency.

- A CPU clock frequency is essentially an operation cycle that runs every so often. So when some documentation says that its CPU runs at 80 MHz, what they mean is that the **CPU runs that operation 80 million times per second**.
- Now let's assume we want the timer to `do_something()` *50 thousand times* every second (or clock cycle). Using the formulae above we can work out the prescaler as follows:
	- $Divider = \frac{80\times10^6 Hz}{50\times10^3Hz} = 1600$



