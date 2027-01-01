<p align="center"><img src="branding/icon.png" width="140" alt="NOTORYX ASYLUM icon"></p>

# NOTORYX ASYLUM Releases

**Escape conventional communication.**

Finished builds of NOTORYX ASYLUM, an off-grid messenger for MeshCore LoRa radios. No build has been released yet.

Builds will appear under [Releases](https://github.com/NotoryxAppDev/NOTORYX-ASYLUM-RELEASES/releases). ASYLUM installs next to NOTORYX Core and does not replace it.

Not a replacement for emergency services or a satellite messenger.

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX ASYLUM is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. A region, a preset or a channel name in the app, or a frequency such as 915 MHz, is not proof of compliance.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands. SARNEG code words hide meaning too, so don't use them on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Off-grid doesn't mean anonymous.** Public channels, node names, adverts and shared positions can be seen by anyone in range, and online too if a node that hears them passes them on. Before you share an export, log or screenshot, take out private messages, node IDs, addresses, locations and keys.
- **What stays and what leaves.** NOTORYX ASYLUM needs no account and has no ads or usage analytics. Messages, contacts and settings are stored on your device. Message history isn't encrypted by the app unless you turn that on. Online maps, elevation and GIFs contact outside services, which see your IP address. MQTT, community moderation, coverage sharing and network stats sharing send data only if you turn them on.
- **Testing is limited.** Builds are checked by automated tests and a mesh simulator, not across a wide range of phones and radios.
- **Not for emergencies or life safety.** SOS, check-ins and alerts only reach people on the mesh who are in range. They don't contact 911 or any emergency service, and delivery is never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
