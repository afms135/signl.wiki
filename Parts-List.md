The following parts list is exhaustive, including all passive and active electronics and hardware necessary to construct the final system.
A more intuitive bill of materials has been generated and is available here: [Hardware/bom/BillOfMaterials.html](https://github.com/afms135/signl/blob/master/Hardware/bom/BillOfMaterials.html), using the KiCAD plugin [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom). This can be viewed in any web browser for an easy assembly and purchasing experience.
Part specific datasheets and supplier links* can be found as part of the schematic sheet [Hardware/Hardware.sch](https://github.com/afms135/signl/blob/master/Hardware/Hardware.sch) and bill of materials.

*Supplier choice is not intended to promote these distributors, as such, manufacturer datasheet links are included to allow comparable parts and suppliers to be used.

| Part                         | Silkscreen Reference                | Value            | Footprint                      | Quantity |
|------------------------------|-------------------------------------|------------------|--------------------------------|----------|
| TANTALUM CAPACITOR           | C8, C12, C15, C16, C27, C28         | 1u               | 3528-12                        | 6        |
| TANTALUM CAPACITOR           | C17, C18, C24, C25, C26             | 10u              | 7343-15                        | 5        |
| ELECTROLYTIC CAPACITOR       | C29, C30                            | 220u             | CP_Elec_8x10                   | 2        |
| MULTILAYER CERAMIC CAPACITOR | C1, C2, C3, C4, C5, C6, C7, C9, C10 | 1u               | 0603_1608                      | 9        |
| MULTILAYER CERAMIC CAPACITOR | C11, C13, C14                       | 220p             | 0603_1608                      | 3        |
| MULTILAYER CERAMIC CAPACITOR | C19, C20, C21, C22, C23             | 0.1u             | 0805_2012                      | 5        |
| RESISTOR                     | R1, R2, R3, R4, R5, R12, R13        | 10k              | 0805_2012                      | 7        |
| RESISTOR                     | R6, R15, R16, R17, R18              | 47k              | 0805_2012                      | 5        |
| RESISTOR                     | R7, R8, R9, R10                     | 5.6k             | 0805_2012                      | 4        |
| RESISTOR                     | R14, R19, R20                       | 100              | 0805_2012                      | 3        |
| RESISTOR                     | R11                                 | 680              | 0805_2012                      | 1        |
| 10-bit ADC                   | U1                                  | MCP3004          | SOIC-14                        | 1        |
| AUDIO CODEC                  | U2                                  | WM8731SEDS       | SSOP-28                        | 1        |
| 12 MHz CLOCK OSCILLATOR      | Y1                                  | CO4305-12.000    | CO4305-12.000**                 | 1        |
| TACTILE JOYSTICK             | SW1                                 | JS5208           | JS5208**                        | 1        |
| MONOCHROME LCD               | DS1                                 | DOGM128W-6       | DOGM128W**                      | 1        |
| OFFBOARD CONNECTOR           | RV1, RV2, RV3, RV4                  | 10k              | Molex_KK-25-1x03-Vertical      | 4        |
| OFFBOARD CONNECTOR           | RV5                                 | 100k             | Molex_KK-25-1x03-Vertical      | 1        |
| OFFBOARD CONNECTOR           | J2                                  | MICIN            | Molex_KK-25-1x02-Vertical      | 1        |
| OFFBOARD CONNECTOR           | J1                                  | LINEIN           | Molex_KK-25-1x03-Vertical      | 1        |
| OFFBOARD CONNECTOR           | J4                                  | LOUT             | Molex_KK-25-1x03-Vertical      | 1        |
| OFFBOARD CONNECTOR           | J5                                  | HPOUT            | Molex_KK-25-1x03-Vertical      | 1        |
| OFFBOARD CONNECTOR           | J3                                  | Raspberry_Pi_2_3 | PinHeader-2x20-2.54mm-Vertical | 1        |
| RASPBERRY PI 3 MODEL B+      |                                     |                  |                                | 1        |
| CONTROL POTENTIOMETER        | RV1, RV2, RV3, RV4                  | 10k LINEAR       |                                | 4        |
| BIAS POTENTIOMETER           | RV5                                 | 100k LINEAR      |                                | 1        |
| 1/4" STEREO AUDIO JACK       | J1, J2, J4, J5                      |                  |NMJ6HCD2 TRS Stereo Jack        | 4        |
| GPIO RIBBON CABLE            | J3                                  |                  |                                |    | 1      |
|3mm CAST ACRYLIC SHEET        |                                     | A4 Sheet         |                                                                      | 1        |
|M2 MACHINE SCREW              |                                     |                  |                                                             | 4        |              

**Schematic symbols and footprints for use with KiCAD have been included [Hardware/signl.lib](https://github.com/afms135/signl/blob/master/Hardware/signl.lib) and [Hardware/signl.pretty](https://github.com/afms135/signl/tree/master/Hardware/signl.pretty).