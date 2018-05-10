Welcome to the stm32f746 wiki!

Мои ошибки:
  - не проинициализировал ноги GPIO
    * [SDRAM] UDQM
    * [SDRAM] LDQM
    * [SDRAM] PB0
    * [SDRAM] PB1
   думал, в инициализации SDRAM они не участвуют

  - не задал ногам GPIO режим VERY HIGH SPEED

  - не поставил...

допишу позже, там какой-то пипец в настройках
   FMC_Bank5_6->SDCR[0] |= ~FMC_SDCR1_RPIPE_0; //!!!!!!!!!

но с этим работает!
КАК ТАК?????




