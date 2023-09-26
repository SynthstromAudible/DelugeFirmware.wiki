# Registers and channels used in the code

This includes all named mentions of DMA related registers, theoretically direct address referencing is possible in unknown areas of the code. Channel numbers and define names are always in the same order and used channels are extracted also from function calls.

Register |   | Function | Channel | Channel name
-- | -- | -- | -- | --
N0DA_n | oled.c | oledDMAInit | 4 | OLED_SPI_DMA_CHANNEL
  | uart.c | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_PeriReqInit | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
N1DA_n | uart.c | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
N0SA_n | uart.c | uartFlush | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  | oled.cpp | OLED::freezeWithError | 4 | OLED_SPI_DMA_CHANNEL
  | oled_low_level.c | oledSelectingComplete | 4 | OLED_SPI_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_PeriReqInit | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
N1SA_n | uart.c | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
N0TB_n | uart.c | uartFlush | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  | oled.cpp | OLED::freezeWithError | 4 | OLED_SPI_DMA_CHANNEL
  | oled_low_level.c | oledSelectingComplete | 4 | OLED_SPI_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_PeriReqInit | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
CRSA_n | main.c | int_irq6 | 6 | SSI_TX_DMA_CHANNEL
  | ssi.c | getTxBufferCurrentPlace | 6 | SSI_TX_DMA_CHANNEL
  | midi_engine.cpp | brdyOccurred | 6 | SSI_TX_DMA_CHANNEL
  | sio_char.c | midiUartDmaRxTimingLinkDescriptor | 6 | SSI_TX_DMA_CHANNEL
  | r_usb_hreg_abs.c | usb_hstd_interrupt_handler | 6 | SSI_TX_DMA_CHANNEL
  | r_usb_preg_abs.c | usb_pstd_interrupt_handler | 6 | SSI_TX_DMA_CHANNEL
CRDA_n | ssi.c | getRxBufferCurrentPlace | 7 | SSI_RX_DMA_CHANNEL
  | uart.c | uartGetChar | 12 | PIC_RX_DMA_CHANNEL
  | uart.c | uartGetCharWithTiming | 13 | MIDI_RX_DMA_CHANNEL
CRTB_n | sd_dev_dmacdrv.c | sd_DMAC_Close | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
CHSTAT_n | pic.h | waitForFlush | 10 | PIC_TX_DMA_CHANNEL
  | oled.cpp | OLED::freezeWithError | 4 | OLED_SPI_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_Open   sd_DMAC_Close   sd_DMAC_Get_Endflag | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
CHCTRL_n | dmac.c | dmaChannelStart | 10   12   11   14   13   6   7 | PIC_TX_DMA_CHANNEL   PIC_RX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL   MIDI_RX_TIMING_DMA_CHANNEL   MIDI_RX_DMA_CHANNEL   SSI_TX_DMA_CHANNEL   SSI_RX_DMA_CHANNEL
  | oled.c | oledDMAInit | 4 | OLED_SPI_DMA_CHANNEL
  | uart.c | uartFlushIfNotSending   tx_interrupt   initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  | oled.cpp | OLED::freezeWithError | 4 | OLED_SPI_DMA_CHANNEL
  | oled_low_level.c | oledSelectingComplete | 4 | OLED_SPI_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_Open   sd_DMAC_Close | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
CHCFG_n | deluge.cpp | deluge_main | 4 | OLED_SPI_DMA_CHANNEL
  | dmac.c | initDMAWithLinkDescriptor | 6   7   14   12   13 | SSI_TX_DMA_CHANNEL   SSI_RX_DMA_CHANNEL   MIDI_RX_TIMING_DMA_CHANNEL   PIC_RX_DMA_CHANNEL   MIDI_RX_DMA_CHANNEL
  | oled.c | oledDMAInit | 4 | OLED_SPI_DMA_CHANNEL
  | uart.c | uartFlush | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  |   | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
  | sd_dev_dmacdrv.c | sd_DMAC_PeriReqInit | 3   2 | SD0_DMA_CHANNEL   SD1_DMA_CHANNEL
CHITVL_n | oled.c | oledDMAInit | 4 | OLED_SPI_DMA_CHANNEL
  | uart.c | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
CHEXT_n | oled.c | oledDMAInit | 4 | OLED_SPI_DMA_CHANNEL
  | uart.c | initUartDMA | 10   11 | PIC_TX_DMA_CHANNEL   MIDI_TX_DMA_CHANNEL
NXLA_n | dmac.c | initDMAWithLinkDescriptor | 6   7   14   12   13 | SSI_TX_DMA_CHANNEL   SSI_RX_DMA_CHANNEL   MIDI_RX_TIMING_DMA_CHANNEL   PIC_RX_DMA_CHANNEL   MIDI_RX_DMA_CHANNEL

# Channel configuration

Work in progress

Channel | Channel name | Configuration
-- | -- | --
2 | SD1_DMA_CHANNEL |  
3 | SD0_DMA_CHANNEL |  
4 | OLED_SPI_DMA_CHANNEL |  
6 | SSI_TX_DMA_CHANNEL |  
7 | SSI_RX_DMA_CHANNEL |  
10 | PIC_TX_DMA_CHANNEL |  
11 | MIDI_TX_DMA_CHANNEL |  
12 | PIC_RX_DMA_CHANNEL |  
13 | MIDI_RX_DMA_CHANNEL |  
14 | MIDI_RX_TIMING_DMA_CHANNEL |  