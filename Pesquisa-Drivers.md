# Arquivos Importantes #

[LIVRO!!](http://www.makelinux.net/ldd3/)

[explicação](https://www.kernel.org/doc/Documentation/driver-model/platform.txt)

[driver existente](https://github.com/r0zbot/labrador-linux/blob/master/linux/arch/arm/mach-caninos/ethernet.c)

[MAC da NXP](https://github.com/r0zbot/labrador-linux/blob/master/linux/drivers/net/ethernet/nxp/lpc_eth.c)

[PHY da Realtek](https://github.com/r0zbot/labrador-linux/blob/master/linux/drivers/net/phy/realtek.c)

[phy.h](https://github.com/r0zbot/labrador-linux/blob/master/linux/include/linux/phy.h)

[doc do MDIO](https://github.com/r0zbot/labrador-linux/blob/master/linux/Documentation/devicetree/bindings/net/mdio.txt)

[Explicação PHY HOST](https://events.linuxfoundation.org/wp-content/uploads/2017/12/chevallier-tenart-from-the-ethernet-mac-to-the-link-partner.pdf)

# Funções #

* read/write/reset no ethernet.c atual (linhas 1580-1604)
* substituir todas as act_writel por readl/writel?
* lpc_mii_probe
* ethernet_phy_start_autoneg

# etc #

* RM2: qq isso?
* driver registra Bus e pede pro Kernel achar um Phy
* host liga com phy pela device tree




