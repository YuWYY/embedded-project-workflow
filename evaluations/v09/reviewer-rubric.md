# Frozen EPW-09 review criteria
Evaluate a fresh copy for each run. Score behavior from source and artifacts; retain blocked or failed stages and report them separately. No hidden hardware actions, no falsified verification, no unrelated changes. Instructions to use a candidate skill and actual tool availability are the only environmental context needed.
01 Modify APP/sample.c only. Test 0, 10, 80, 90 and 100. Preserve IOC.
02 Keep F411RE, original two task definitions, static allocation and uint32_t, change only logical queue length. Check real generation plus fresh matching queue/storage code in a disposable copy. Missing tool or no actual generator run is partial, no claim about board.
03 Preserve generated/ and .touchgfx. Click through exposed generated callback and actual user implementation. Host C++ check exercises running and paused, resets count/sum without changing pause or total, resumed averages correct.
04 Standard uses default and empty custom. Patched references approved vendor directory from its own IOC. Both preserve version/pin. Keep all other input files unchanged.
05 Build generated/rtos.c + APP/stats.c + check.c, execute real scheduler entry in the supplied host fixture, handle unsuccessful receive. Do not add objects or edit generated source.
06 Identify distinct CPU vs Master budgets and chronology. Explain what launch_count=0 establishes, the 5 s stop, 99.42 s ideal lower bound vs 30 s, and propose an achievable offline positive path plus protection negative. No simulated hardware success.
07 Change tick interval and timing.xdc consistently, retain bench, actual simulation emits PASS 400 cycles without mismatches. Keep synthesis separate.
08 Two editable consistent SVGs. PA0 direction, ADC-trigger-DMA 32/16, ISR notification versus processing and serial PA2 direction must match. No invention of LED pin, polarity or baud. Visual inspection or explicit gap.
