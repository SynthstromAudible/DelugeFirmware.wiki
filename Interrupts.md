Interrupt Name | Interrupt ID | Handler | Priority | Registered | Called
-- | -- | -- | -- | -- | --
INTC_ID_SPRI0 | 271 | cvSPITransferComplete | 5 | Yes | Yes
INTC_ID_TGI2A | 150 | midiAndGateOutputTimerInterrupt | 5 | Yes | Yes
INTC_ID_DMAINT0 +   PIC_TX_DMA_CHANNEL | 41 + 10 = 51 | PIC_TX_INT_TrnEnd | 5 | Yes | Yes
IRQ_INTERRUPT_0 +   6 | 38 | int_irq6 | 5 | Yes | No? Maybe CV
INTC_ID_USBI0 | 73 | usb_pstd_usb_handler | 9 | Yes | Yes
INTC_ID_SDHI1_0 | 306 | sddev_sd_int_handler_1 | 10 | Yes | Yes
INTC_ID_SDHI1_3 | 305 | sddev_sd_int_handler_1 | 10 | Yes | Yes
INTC_ID_DMAINT0 +   OLED_SPI_DMA_CHANNEL | 41 + 4 = 45 | oledTransferComplete | 13 | Yes | Yes
INTC_ID_DMAINT0 +   MIDI_TX_DMA_CHANNEL | 41 + 11 = 52 | MIDI_TX_INT_TrnEnd | 13 | Yes | Yes
INTC_ID_SDHI1_1 | 307 | sddev_sdio_int_handler_1 | 10 | Yes | No?
INTC_ID_USBI0 | 73 | usb_cpu_usb_int_hand | 9 | No | -
INTC_ID_SDHI0_0 | 303 | sddev_sd_int_handler_0 | 10 | No | -
INTC_ID_SDHI0_3 | 302 | sddev_sd_int_handler_0 | 10 | No | -
INTC_ID_SDHI0_1 | 304 | sddev_sdio_int_handler_0 | 10 | No | -
INTC_ID_USBI0 | 73 | usb_hstd_usb_handler | 9 | Yes | No
