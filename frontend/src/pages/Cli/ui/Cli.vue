<template>
  <q-page class="column items-center bg-black q-pa-sm" :style-fn="myTweak">
    <div ref="terminalWrapper" class="fit relative-position overflow-hidden">
      <div ref="terminalContainer" class="fit" />

      <span v-if="ghostText" class="cli-ghost-text" :style="ghostStyle">{{
        ghostText
      }}</span>

      <div
        v-if="suggestions.length || (showDocs && activeDoc)"
        class="cli-intelli-anchor"
        :class="{ 'is-below': popupBelow }"
        :style="popupStyle"
      >
        <div v-if="suggestions.length" class="cli-intelli-popup">
          <div
            v-for="(item, idx) in suggestions"
            :key="item.text"
            :class="['cli-intelli-item', { active: idx === selectedIndex }]"
            @mousedown.prevent="applySuggestion(idx)"
          >
            <span class="cmd">{{ item.text }}</span>
            <span class="desc">{{ item.desc }}</span>
          </div>
        </div>

        <div v-if="showDocs && activeDoc" class="cli-doc-card">
          <div class="cli-doc-header">
            <span class="cli-doc-title">{{ activeDoc.title }}</span>
            <a
              class="cli-doc-link"
              href="https://docs.flipper.net/zero/development/cli"
              target="_blank"
              rel="noopener noreferrer"
              @mousedown.stop
            >
              docs
            </a>
          </div>
          <div class="cli-doc-usage">{{ activeDoc.usage }}</div>
          <div class="cli-doc-desc">{{ activeDoc.desc }}</div>
          <div v-if="activeDoc.example" class="cli-doc-example">
            {{ activeDoc.example }}
          </div>
        </div>
      </div>

      <q-btn
        color="black"
        icon="tune"
        class="absolute-top-right q-ma-sm z-top shadow-2 q-mr-lg"
      >
        <q-menu dark :offset="[0, 10]">
          <q-list
            dark
            bordered
            separator
            style="min-width: 100px; border-width: 2px"
          >
            <q-item
              v-if="foundDumpOnStartup && dump && term"
              clickable
              v-close-popup
              @click="term.write(dump)"
            >
              <q-item-section avatar
                ><q-icon name="mdi-history"
              /></q-item-section>
              <q-item-section>Restore history</q-item-section>
            </q-item>
            <q-item clickable v-close-popup @click="downloadDump">
              <q-item-section avatar
                ><q-icon name="mdi-download"
              /></q-item-section>
              <q-item-section>Download history</q-item-section>
            </q-item>
            <q-item
              class="text-negative"
              clickable
              v-close-popup
              @click="clearDump"
            >
              <q-item-section avatar
                ><q-icon name="mdi-delete"
              /></q-item-section>
              <q-item-section>Clear history</q-item-section>
            </q-item>
            <q-item class="text-center">
              <q-item-section class="col-grow">Font size</q-item-section>
              <q-item-section>
                <q-btn
                  dense
                  color="black"
                  icon="mdi-minus"
                  @click="fontSize--"
                />
              </q-item-section>
              <q-item-section>{{ fontSize }}</q-item-section>
              <q-item-section>
                <q-btn
                  dense
                  color="black"
                  icon="mdi-plus"
                  @click="fontSize++"
                />
              </q-item-section>
            </q-item>
          </q-list>
        </q-menu>
      </q-btn>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { onMounted, onBeforeUnmount, watch, ref, computed } from 'vue'
import { Terminal } from '@xterm/xterm'
import { FitAddon } from '@xterm/addon-fit'
import { SerializeAddon } from '@xterm/addon-serialize'
import asyncSleep from 'simple-async-sleep'

import { FlipperModel } from 'entity/Flipper'
import { FlipperWeb } from 'src/shared/lib/flipperJs'

const flipperStore = FlipperModel.useFlipperStore()

interface CliDoc {
  title: string
  usage: string
  desc: string
  example?: string
}

interface CliSpec {
  usage: string
  desc: string
  args?: string[]
  example?: string
  sub?: Record<string, CliSpec>
}

interface CliSuggestion {
  text: string
  desc: string
  insert: string
  doc: CliDoc
}

const spec = (
  usage: string,
  desc: string,
  args?: string[],
  example?: string,
  sub?: Record<string, CliSpec>
): CliSpec => ({ usage, desc, args, example, sub })

const ESC = String.fromCharCode(27)
const ANSI_REGEX = new RegExp(`${ESC}\\[[0-9;]*[a-zA-Z]`, 'g')

const commands = new Map<string, CliSpec>(
  Object.entries({
    storage: spec(
      'storage <subcommand> [path] [args]',
      'Manages files and directories on internal (/int) and SD card (/ext) storage.',
      undefined,
      'storage list /ext',
      {
        info: spec('storage info </int|/ext>', 'Displays filesystem type, total size, and free space.', ['/ext', '/int'], 'storage info /ext'),
        format: spec('storage format </ext>', 'Formats the specified storage volume.', ['/ext'], 'storage format /ext'),
        list: spec('storage list <path>', 'Lists files and directories in the specified path.', ['/ext', '/int', '/any'], 'storage list /ext/apps'),
        tree: spec('storage tree <path>', 'Recursively prints the directory tree under the given path.', ['/ext', '/int'], 'storage tree /ext/subghz'),
        read: spec('storage read <path>', 'Reads a file and prints its size and contents to the CLI.', ['/ext/'], 'storage read /ext/test.txt'),
        read_chunks: spec('storage read_chunks <path> <chunk_size>', 'Reads a file in chunks of the specified byte size.', ['/ext/'], 'storage read_chunks /ext/test.txt 64'),
        write: spec('storage write <path>', 'Writes CLI input into a file. Press Ctrl+C to finish.', ['/ext/'], 'storage write /ext/note.txt'),
        write_chunk: spec('storage write_chunk <path> <size>', 'Writes an exact number of bytes into a file.', ['/ext/'], 'storage write_chunk /ext/data.bin 16'),
        copy: spec('storage copy <src_path> <dst_path>', 'Copies a file or directory to a new path.', ['/ext/'], 'storage copy /ext/a.txt /ext/b.txt'),
        remove: spec('storage remove <path>', 'Removes a file or empty directory.', ['/ext/'], 'storage remove /ext/old.txt'),
        rename: spec('storage rename <old_path> <new_path>', 'Renames or moves a file or directory.', ['/ext/'], 'storage rename /ext/a.txt /ext/b.txt'),
        mkdir: spec('storage mkdir <path>', 'Creates a new directory at the specified path.', ['/ext/'], 'storage mkdir /ext/my_folder'),
        md5: spec('storage md5 <path>', 'Calculates and prints the MD5 checksum of a file.', ['/ext/'], 'storage md5 /ext/file.bin'),
        stat: spec('storage stat <path>', 'Displays file/directory type and size in bytes.', ['/ext/'], 'storage stat /ext/file.bin'),
        timestamp: spec('storage timestamp <path>', 'Displays the last modified Unix timestamp of a file.', ['/ext/'], 'storage timestamp /ext/file.bin')
      }
    ),
    subghz: spec(
      'subghz <subcommand> [args]',
      'Controls the CC1101 Sub-GHz transceiver for TX, RX, RAW decoding, and chat.',
      undefined,
      'subghz rx 433920000',
      {
        tx: spec('subghz tx <hex_key> [freq] [te] [repeat] [device]', 'Transmits a Princeton key at the given frequency in Hz.', ['433920000', '315000000', '868350000'], 'subghz tx 000001 433920000 403 10'),
        rx: spec('subghz rx [freq] [device]', 'Receives and decodes Sub-GHz signals on the specified frequency.', ['433920000', '315000000', '868350000'], 'subghz rx 433920000'),
        rx_raw: spec('subghz rx_raw [freq] [device]', 'Receives a Sub-GHz signal in RAW pulse timing format.', ['433920000', '315000000', '868350000'], 'subghz rx_raw 433920000'),
        decode_raw: spec('subghz decode_raw <file_path>', 'Decodes a saved RAW .sub file and prints protocol data.', ['/ext/subghz/'], 'subghz decode_raw /ext/subghz/raw.sub'),
        tx_from_file: spec('subghz tx_from_file <file_path> [repeat] [device]', 'Transmits a saved .sub signal file from storage.', ['/ext/subghz/'], 'subghz tx_from_file /ext/subghz/gate.sub 1'),
        chat: spec('subghz chat [freq] [device]', 'Starts interactive text chat over Sub-GHz radio.', ['433920000', '868350000'], 'subghz chat 433920000'),
        tx_carrier: spec('subghz tx_carrier [freq] [device]', 'Transmits a continuous unmodulated carrier wave (Debug mode).', ['433920000'], 'subghz tx_carrier 433920000'),
        rx_carrier: spec('subghz rx_carrier [freq] [device]', 'Measures live RSSI on the specified frequency (Debug mode).', ['433920000'], 'subghz rx_carrier 433920000')
      }
    ),
    loader: spec(
      'loader <list|open|close|info|signal>',
      'Lists, launches, inspects, and closes Flipper Zero applications.',
      undefined,
      'loader open Sub-GHz',
      {
        list: spec('loader list', 'Lists all available built-in applications.'),
        open: spec('loader open <app_name_or_fap> [args]', 'Opens an app by name or .fap path with optional arguments.', ['/ext/apps/'], 'loader open /ext/apps/GPIO/uart.fap'),
        close: spec('loader close', 'Closes the currently running application.'),
        info: spec('loader info', 'Displays loader state and the active application.'),
        signal: spec('loader signal <signal> [arg]', 'Sends a signal event to the active application.')
      }
    ),
    power: spec(
      'power <off|reboot|reboot2dfu|info|debug|5v|3v3>',
      'Controls device power states, battery telemetry, and GPIO power rails.',
      undefined,
      'power info',
      {
        off: spec('power off', 'Powers off the Flipper Zero.'),
        reboot: spec('power reboot', 'Reboots the device into normal OS mode.'),
        reboot2dfu: spec('power reboot2dfu', 'Reboots the device into STM32 DFU bootloader mode.'),
        info: spec('power info', 'Displays battery charge, voltage, current, temperature, and health.'),
        debug: spec('power debug', 'Displays raw charger and fuel gauge IC register diagnostics.'),
        '5v': spec('power 5v <1|0>', 'Enables (1) or disables (0) 5V power on GPIO pin 1.', ['1', '0'], 'power 5v 1'),
        '3v3': spec('power 3v3 <1|0>', 'Enables (1) or disables (0) 3.3V power on GPIO pin 9 (Debug mode).', ['1', '0'], 'power 3v3 1')
      }
    ),
    gpio: spec(
      'gpio <mode|set|read> <pin> [0|1]',
      'Controls GPIO pin modes and reads or writes pin logic states.',
      undefined,
      'gpio mode PA7 1',
      {
        mode: spec('gpio mode <pin_name> <0|1>', 'Sets a GPIO pin to input (0) or output (1) mode.', ['PA7', 'PA6', 'PA4', 'PB3', 'PB2', 'PC3', 'PC1', 'PC0'], 'gpio mode PA7 1'),
        set: spec('gpio set <pin_name> <0|1>', 'Sets an output GPIO pin to low (0) or high (1).', ['PA7 1', 'PA7 0', 'PA6 1', 'PA6 0', 'PC3 1', 'PC3 0'], 'gpio set PA7 1'),
        read: spec('gpio read <pin_name>', 'Reads the current logic state (0 or 1) of a GPIO pin.', ['PA7', 'PA6', 'PA4', 'PB3', 'PB2', 'PC3', 'PC1', 'PC0'], 'gpio read PA7')
      }
    ),
    bt: spec(
      'bt <info|hci_info|tx_carrier|tx_pt|rx>',
      'Displays Bluetooth stack/HCI info and runs BLE RF hardware tests.',
      undefined,
      'bt hci_info',
      {
        info: spec('bt info', 'Displays Bluetooth radio stack status and configuration.'),
        hci_info: spec('bt hci_info', 'Displays Bluetooth Host Controller Interface (HCI) info.'),
        tx_carrier: spec('bt tx_carrier <channel> <power>', 'Transmits a BLE carrier on channel 0-39 at power 0-6 (Debug mode).', ['0', '19', '39']),
        tx_pt: spec('bt tx_pt <channel> <pattern> <datarate>', 'Starts BLE packet transmission test (Debug mode).', ['0', '19', '39']),
        rx: spec('bt rx <channel> <datarate>', 'Starts BLE receiver test on channel 0-39 (Debug mode).', ['0', '19', '39'])
      }
    ),
    crypto: spec(
      'crypto <encrypt|decrypt|has_key|store_key>',
      'Uses the STM32WB secure enclave for key provisioning and AES operations.',
      undefined,
      'crypto has_key 1',
      {
        encrypt: spec('crypto encrypt <key_slot> <iv_hex>', 'Encrypts plaintext using a secure enclave key slot and 16-byte IV.', ['1']),
        decrypt: spec('crypto decrypt <key_slot> <iv_hex>', 'Decrypts hex ciphertext using a secure enclave key slot and IV.', ['1']),
        has_key: spec('crypto has_key <key_slot>', 'Checks if a key is stored in secure enclave slot 1-100.', ['1'], 'crypto has_key 1'),
        store_key: spec('crypto store_key <simple|master|encrypted> <key_size> <slot>', 'Provisions a key into the specified secure enclave slot.', ['simple', 'master', 'encrypted'])
      }
    ),
    nfc: spec(
      'nfc <detect|emulate|field>',
      'Detects and emulates 13.56 MHz NFC cards or turns on the RF carrier field.',
      undefined,
      'nfc detect',
      {
        detect: spec('nfc detect', 'Detects an NFC card and prints its UID, ATQA, and SAK.'),
        emulate: spec('nfc emulate', 'Emulates a basic NFC tag.'),
        field: spec('nfc field', 'Enables the 13.56 MHz NFC carrier field continuously (Debug mode).')
      }
    ),
    rfid: spec(
      'rfid <read|write|emulate>',
      'Reads, writes, and emulates 125 kHz LF RFID cards in ASK and PSK modes.',
      undefined,
      'rfid read',
      {
        read: spec('rfid read [normal|indala]', 'Reads a 125 kHz RFID card in ASK and PSK modes.', ['normal', 'indala']),
        write: spec('rfid write <key_type> <key_data>', 'Writes the protocol and hex key data to a writable 125 kHz tag.', ['EM4100', 'H10301', 'Indala26'], 'rfid write EM4100 0102030405'),
        emulate: spec('rfid emulate <key_type> <key_data>', 'Emulates a 125 kHz RFID card with the given protocol and hex data.', ['EM4100', 'H10301', 'Indala26'], 'rfid emulate EM4100 0102030405')
      }
    ),
    ir: spec(
      'ir <rx|tx|universal>',
      'Receives and transmits decoded or RAW infrared remote control signals.',
      undefined,
      'ir tx NEC 04 08',
      {
        rx: spec('ir rx [raw]', 'Reads infrared signals and prints decoded values or RAW timings.', ['raw']),
        tx: spec('ir tx <protocol> <address> <command>', 'Transmits a protocol-encoded IR signal or RAW timings.', ['NEC', 'NECext', 'Samsung32', 'RC5', 'RC6', 'SIRC', 'RAW'], 'ir tx NEC 04 08'),
        universal: spec('ir universal', 'Runs universal infrared remote transmission tests.')
      }
    ),
    ikey: spec(
      'ikey <read|write|emulate>',
      'Reads, writes, and emulates 1-Wire iButton keys (Dallas, Cyfral, Metakom).',
      undefined,
      'ikey read',
      {
        read: spec('ikey read', 'Reads an iButton key touched to the 1-Wire contact.'),
        write: spec('ikey write <key_type> <key_data>', 'Writes an iButton key of the given protocol and hex data.', ['Dallas', 'Cyfral', 'Metakom']),
        emulate: spec('ikey emulate <key_type> <key_data>', 'Emulates an iButton key on the 1-Wire contact.', ['Dallas', 'Cyfral', 'Metakom'])
      }
    ),
    input: spec(
      'input <dump|send>',
      'Monitors hardware button presses or injects synthetic button events.',
      undefined,
      'input send ok short',
      {
        dump: spec('input dump', 'Prints real-time button press, short, long, and release events.'),
        send: spec('input send <up|down|left|right|ok|back> <press|release|short|long|repeat>', 'Simulates a hardware button event on the device.', ['up', 'down', 'left', 'right', 'ok', 'back'], 'input send ok short')
      }
    ),
    update: spec(
      'update <install|backup|restore> <path>',
      'Installs firmware updates or backs up and restores internal storage.',
      undefined,
      'update install /ext/update/update.fuf',
      {
        install: spec('update install <path_to_fuf>', 'Installs a firmware update from an update.fuf manifest.', ['/ext/update/']),
        backup: spec('update backup <archive.tar>', 'Backs up internal /int storage into a .tar archive.', ['/ext/']),
        restore: spec('update restore <archive.tar>', 'Restores internal /int storage from a .tar backup.', ['/ext/'])
      }
    ),
    sysctl: spec(
      'sysctl <debug|log_level|heap_trace> <value>',
      'Reads or updates system control flags such as Debug mode and log level.',
      undefined,
      'sysctl debug 1',
      {
        debug: spec('sysctl debug <0|1>', 'Disables (0) or enables (1) Debug mode.', ['1', '0']),
        log_level: spec('sysctl log_level <none|error|warn|info|debug|trace>', 'Sets global system log verbosity.', ['none', 'error', 'warn', 'info', 'debug', 'trace']),
        heap_trace: spec('sysctl heap_trace <none|all|tree>', 'Configures heap allocation tracing mode.', ['none', 'all', 'tree'])
      }
    ),
    info: spec(
      'info <device|power|power_debug>',
      'Displays device identification or power and battery telemetry.',
      undefined,
      'info device',
      {
        device: spec('info device', 'Displays hardware revision, firmware version, and unique IDs.'),
        power: spec('info power', 'Displays battery charge, voltage, current, and temperature.'),
        power_debug: spec('info power_debug', 'Displays low-level battery charger and fuel gauge info.')
      }
    ),
    onewire: spec(
      'onewire <search>',
      'Interacts with devices connected to the 1-Wire bus.',
      undefined,
      undefined,
      {
        search: spec('onewire search', 'Scans the 1-Wire bus and prints detected device ROM addresses.')
      }
    ),
    led: spec('led <r|g|b|bl> <0-255>', 'Sets RGB LED channel (r, g, b) or LCD backlight (bl) brightness.', ['r', 'g', 'b', 'bl'], 'led r 255'),
    vibro: spec('vibro <1|0>', 'Turns the vibration motor on (1) or off (0).', ['1', '0'], 'vibro 1'),
    log: spec('log [error|warn|info|debug|trace]', 'Attaches to the live system log stream. Press Ctrl+C to detach.', ['error', 'warn', 'info', 'debug', 'trace'], 'log debug'),
    i2c: spec('i2c', 'Scans the external I2C bus (PC0=SCL, PC1=SDA) and lists device addresses.'),
    device_info: spec('device_info', 'Prints complete hardware, board, firmware, and radio stack properties.'),
    date: spec('date [YYYY-MM-DD HH:MM:SS weekday]', 'Displays or sets the RTC date and time (weekday: 1=Mon to 7=Sun).', undefined, 'date 2026-12-31 12:00:00 4'),
    free: spec('free', 'Displays total, free, minimum free, and largest contiguous heap RAM.'),
    free_blocks: spec('free_blocks', 'Lists individual free heap blocks and memory fragmentation details.'),
    ps: spec('ps', 'Lists running FreeRTOS threads with priority, state, and stack watermark.'),
    top: spec('top [interval_ms]', 'Displays live thread CPU usage and memory stats. Press Ctrl+C to quit.', undefined, 'top 1000'),
    uptime: spec('uptime', 'Displays elapsed time since the device last booted.'),
    factory_reset: spec('factory_reset', 'Erases internal settings and resets Flipper Zero to factory defaults.'),
    start_rpc_session: spec('start_rpc_session', 'Switches the serial interface from text CLI into Protobuf RPC mode.'),
    js: spec('js <script_path.js>', 'Executes a JavaScript (.js) script from storage.', ['/ext/apps/Scripts/'], 'js /ext/apps/Scripts/demo.js'),
    buzzer: spec('buzzer <frequency_hz> [volume]', 'Plays a tone at the specified frequency on the internal speaker.', undefined, 'buzzer 440'),
    neofetch: spec('neofetch', 'Displays Flipper Zero ASCII art alongside firmware and hardware stats.'),
    reload_ext_cmds: spec('reload_ext_cmds', 'Reloads external CLI commands installed on the SD card.'),
    echo: spec('echo <text>', 'Prints the provided text string back to the terminal.'),
    sleep: spec('sleep <ms>', 'Pauses CLI execution for the specified number of milliseconds.'),
    exit: spec('exit', 'Exits the current CLI session.'),
    help: spec('help', 'Lists all available built-in and external Flipper Zero CLI commands.')
  })
)

const terminalWrapper = ref<HTMLElement | null>(null)
const terminalContainer = ref<HTMLElement | null>(null)
const term = ref<Terminal>()
const fitAddon = ref<FitAddon>()
const serializeAddon = ref<SerializeAddon>()

const fontSize = ref(14)
const dump = ref(localStorage.getItem('cli-dump') ?? '')
const foundDumpOnStartup = Boolean(dump.value)

const inputBuffer = ref('')
const dismissed = ref(false)
const selectedIndex = ref(0)
const showDocs = ref(false)
const canShowGhost = ref(true)

const cursorPos = ref({ x: 0, y: 0 })
const cellSize = ref({ width: 8.4, height: 17 })
const wrapperSize = ref({ width: 800, height: 600 })
const termFontFamily = ref('courier-new, courier, monospace')

let stopDocTimer: ReturnType<typeof setTimeout> | null = null
let awaitingInterrupt = false
let unbind: (() => void) | undefined

const suggestions = computed<CliSuggestion[]>(() => {
  if (dismissed.value) return []
  const trimmed = inputBuffer.value.trimStart()
  if (!trimmed) return []

  const endsWithSpace = /\s$/.test(inputBuffer.value)
  const tokens = trimmed.split(/\s+/)
  const cmdName = tokens[0] ?? ''
  if (!cmdName) return []

  if (tokens.length === 1 && !endsWithSpace) {
    return [...commands.entries()]
      .filter(([name]) => name.startsWith(cmdName) && name !== cmdName)
      .slice(0, 6)
      .map(([name, def]) => ({
        text: name,
        desc: def.desc,
        insert: name.slice(cmdName.length) + (def.sub || def.args ? ' ' : ''),
        doc: { title: name, usage: def.usage, desc: def.desc, example: def.example }
      }))
  }

  const cmd = commands.get(cmdName)
  if (!cmd) return []

  const currentToken = endsWithSpace ? '' : (tokens[tokens.length - 1] ?? '')

  if (
    cmd.sub &&
    ((tokens.length === 1 && endsWithSpace) || (tokens.length === 2 && !endsWithSpace))
  ) {
    return Object.entries(cmd.sub)
      .filter(([name]) => name.startsWith(currentToken) && name !== currentToken)
      .slice(0, 6)
      .map(([name, def]) => ({
        text: name,
        desc: def.desc,
        insert: name.slice(currentToken.length) + (def.args?.length ? ' ' : ''),
        doc: { title: `${cmdName} ${name}`, usage: def.usage, desc: def.desc, example: def.example }
      }))
  }

  const subName = tokens[1] ?? ''
  const target = cmd.sub ? cmd.sub[subName] : cmd
  if (!target?.args) return []

  const title = cmd.sub ? `${cmdName} ${subName}` : cmdName
  return target.args
    .filter((arg) => arg.startsWith(currentToken) && arg !== currentToken)
    .slice(0, 6)
    .map((arg) => ({
      text: arg,
      desc: title,
      insert: arg.slice(currentToken.length),
      doc: { title, usage: target.usage, desc: target.desc, example: target.example }
    }))
})

const activeDoc = computed<CliDoc | null>(() => {
  const pick = suggestions.value[selectedIndex.value]
  if (pick) return pick.doc

  const trimmed = inputBuffer.value.trim()
  if (!trimmed) return null

  const tokens = trimmed.split(/\s+/)
  const cmdName = tokens[0] ?? ''
  const cmd = commands.get(cmdName)
  if (!cmd) return null

  const subName = tokens[1] ?? ''
  const subDef = subName ? cmd.sub?.[subName] : undefined
  const target = subDef ?? cmd
  return {
    title: subDef ? `${cmdName} ${subName}` : cmdName,
    usage: target.usage,
    desc: target.desc,
    example: target.example
  }
})

const ghostText = computed(() =>
  canShowGhost.value ? (suggestions.value[selectedIndex.value]?.insert ?? '') : ''
)

const popupBelow = computed(() => cursorPos.value.y < 230)

const ghostStyle = computed(() => ({
  left: `${cursorPos.value.x}px`,
  top: `${cursorPos.value.y}px`,
  fontSize: `${fontSize.value}px`,
  lineHeight: `${cellSize.value.height}px`,
  fontFamily: termFontFamily.value
}))

const popupStyle = computed(() => {
  const hasList = suggestions.value.length > 0
  const hasDoc = showDocs.value && activeDoc.value !== null
  const estWidth = (hasList ? 320 : 0) + (hasDoc ? 340 : 0) + (hasList && hasDoc ? 8 : 0)
  const left = Math.max(
    8,
    Math.min(cursorPos.value.x, Math.max(8, wrapperSize.value.width - estWidth - 12))
  )

  return popupBelow.value
    ? { left: `${left}px`, top: `${cursorPos.value.y + cellSize.value.height + 6}px` }
    : { left: `${left}px`, bottom: `${Math.max(8, wrapperSize.value.height - cursorPos.value.y + 6)}px` }
})

const updateCursorGeometry = () => {
  if (!term.value || !terminalWrapper.value || !terminalContainer.value) return
  const screen = terminalContainer.value.querySelector<HTMLElement>('.xterm-screen')
  if (!screen || term.value.cols <= 0 || term.value.rows <= 0) return

  const wrapperRect = terminalWrapper.value.getBoundingClientRect()
  const screenRect = screen.getBoundingClientRect()
  const cw = screenRect.width / term.value.cols
  const ch = screenRect.height / term.value.rows

  cellSize.value = { width: cw, height: ch }
  wrapperSize.value = { width: wrapperRect.width, height: wrapperRect.height }
  termFontFamily.value = term.value.options.fontFamily || 'courier-new, courier, monospace'

  const buf = term.value.buffer.active
  cursorPos.value = {
    x: screenRect.left - wrapperRect.left + buf.cursorX * cw,
    y: screenRect.top - wrapperRect.top + buf.cursorY * ch
  }
}

const syncFromTerminal = () => {
  updateCursorGeometry()
  if (!term.value) return

  const buf = term.value.buffer.active
  const absY = buf.baseY + buf.cursorY
  let startY = absY
  while (startY > 0 && buf.getLine(startY)?.isWrapped) {
    startY--
  }

  let fullLine = ''
  for (let y = startY; y <= absY; y++) {
    const lineObj = buf.getLine(y)
    if (!lineObj) continue
    const lineStr = lineObj.translateToString(false)
    if (y === absY) {
      fullLine += lineStr.slice(0, buf.cursorX)
      canShowGhost.value = lineStr.slice(buf.cursorX).trim().length === 0
    } else {
      fullLine += lineStr
    }
  }

  if (fullLine.startsWith('>: ')) {
    const nextInput = fullLine.slice(3)
    if (nextInput !== inputBuffer.value) {
      inputBuffer.value = nextInput
      dismissed.value = false
      selectedIndex.value = 0
      if (stopDocTimer !== null) clearTimeout(stopDocTimer)
      showDocs.value = false
      if (nextInput.trim()) {
        stopDocTimer = setTimeout(() => {
          showDocs.value = true
        }, 300)
      }
    }
  } else {
    inputBuffer.value = ''
    showDocs.value = false
    canShowGhost.value = false
  }
}

const applySuggestion = async (idx: number) => {
  const pick = suggestions.value[idx]
  if (!pick) return
  await flipperStore.flipper?.write(pick.insert)
  term.value?.focus()
}

const myTweak = (offset: number) => ({
  height: offset ? `calc(100vh - ${offset}px)` : '100vh'
})

const downloadDump = () => {
  if (!serializeAddon.value) return
  const dl = document.createElement('a')
  dl.setAttribute('download', 'cli-dump.txt')
  dl.setAttribute('href', 'data:text/plain,' + serializeAddon.value.serialize())
  dl.style.visibility = 'hidden'
  document.body.append(dl)
  dl.click()
  dl.remove()
}

const clearDump = () => {
  dump.value = ''
  localStorage.setItem('cli-dump', '')
}

const handleResize = () => {
  if (!fitAddon.value) return
  fitAddon.value.fit()
  updateCursorGeometry()
}

watch(fontSize, (newSize) => {
  if (!term.value || !fitAddon.value) return
  term.value.options.fontSize = Number(newSize)
  localStorage.setItem('cli-fontSize', String(newSize))
  fitAddon.value.fit()
  updateCursorGeometry()
})

const init = async () => {
  unbind?.()

  if (terminalContainer.value) {
    term.value = new Terminal({
      scrollback: 10_000,
      fontSize: fontSize.value,
      allowProposedApi: true
    })
    fitAddon.value = new FitAddon()
    fitAddon.value.activate(term.value)

    serializeAddon.value = new SerializeAddon()
    serializeAddon.value.activate(term.value)

    term.value.open(terminalContainer.value)
    fitAddon.value.fit()
    updateCursorGeometry()

    window.removeEventListener('resize', handleResize)
    window.addEventListener('resize', handleResize)

    document.querySelector('.xterm')?.setAttribute('style', 'height: 100%')
    term.value.onCursorMove(updateCursorGeometry)

    await asyncSleep(500)
    await flipperStore.flipper?.write(flipperStore.isElectron ? '\x01' : '\r\n\x01\r\n')

    term.value.onData(async (data) => {
      if ((data === '\t' || data === `${ESC}[C`) && suggestions.value.length > 0 && canShowGhost.value) {
        await applySuggestion(selectedIndex.value)
        return
      }

      if (data === `${ESC}[B` && suggestions.value.length > 0) {
        selectedIndex.value = (selectedIndex.value + 1) % suggestions.value.length
        showDocs.value = true
        return
      }

      if (data === `${ESC}[A` && suggestions.value.length > 0) {
        selectedIndex.value =
          (selectedIndex.value - 1 + suggestions.value.length) % suggestions.value.length
        showDocs.value = true
        return
      }

      if (data === ESC && (suggestions.value.length > 0 || showDocs.value)) {
        dismissed.value = true
        showDocs.value = false
        return
      }

      if (data === '\r' || data === '\x03') {
        if (stopDocTimer !== null) clearTimeout(stopDocTimer)
        inputBuffer.value = ''
        showDocs.value = false
      }

      await flipperStore.flipper?.write(data)
    })

    term.value.focus()
  }

  if (flipperStore.flipper instanceof FlipperWeb) {
    await asyncSleep(500)
    await flipperStore.flipper.setReadingMode('text')
  }

  let helpLineBuffer = ''
  let readingHelpList = false

  unbind = flipperStore.flipper?.emitter?.on('cli/output', (data: string) => {
    if (!term.value) return

    helpLineBuffer += data.replace(ANSI_REGEX, '')
    const lines = helpLineBuffer.split(/\r?\n/)
    helpLineBuffer = lines.pop() ?? ''

    for (const line of lines) {
      const trimmed = line.trim()
      if (trimmed === 'Available commands:') {
        readingHelpList = true
        continue
      }
      if (!readingHelpList) continue

      if (
        !trimmed ||
        trimmed.startsWith('If you added') ||
        trimmed.startsWith('Find out more') ||
        trimmed.startsWith('>:')
      ) {
        readingHelpList = false
        continue
      }

      for (const token of trimmed.split(/\s+/)) {
        if (/^[a-z0-9_?!-]+$/i.test(token) && !commands.has(token)) {
          commands.set(token, spec(token, 'External or firmware CLI command discovered from help output.'))
        }
      }
    }

    awaitingInterrupt = !data.includes('>:')
    term.value.write(data, syncFromTerminal)
  })
}

onMounted(async () => {
  if (flipperStore.flipperReady) {
    if (flipperStore.rpcActive) {
      await asyncSleep(500)
      if (flipperStore.flipper instanceof FlipperWeb) {
        await flipperStore.flipper.setReadingMode('text', 'promptBreak')
      }
    }
    init()
  }

  const savedFontSize = localStorage.getItem('cli-fontSize')
  if (savedFontSize) fontSize.value = Number(savedFontSize)
})

watch(
  () => flipperStore.flipperReady,
  (newValue) => {
    if (!newValue) return
    term.value?.dispose()
    init()
  }
)

onBeforeUnmount(async () => {
  window.removeEventListener('resize', handleResize)
  if (stopDocTimer !== null) clearTimeout(stopDocTimer)

  if (awaitingInterrupt) {
    await flipperStore.flipper?.write('\x03')
    awaitingInterrupt = false
  }

  if (serializeAddon.value) {
    localStorage.setItem('cli-dump', serializeAddon.value.serialize())
  }
  unbind?.()
})
</script>

<style>
@import '@xterm/xterm/css/xterm.css';

.cli-ghost-text {
  position: absolute;
  z-index: 15;
  pointer-events: none;
  user-select: none;
  white-space: pre;
  color: rgba(255, 255, 255, 0.36);
}

.cli-intelli-anchor {
  position: absolute;
  z-index: 25;
  display: flex;
  align-items: flex-end;
  gap: 8px;
  pointer-events: auto;
}

.cli-intelli-anchor.is-below {
  align-items: flex-start;
}

.cli-intelli-popup {
  width: 320px;
  background: #141414;
  border: 1px solid #333;
  border-radius: 6px;
  font-family: monospace;
  font-size: 12.5px;
  color: #fff;
  overflow: hidden;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.75);
}

.cli-intelli-item {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 5px 10px;
  cursor: pointer;
}

.cli-intelli-item.active {
  background: #ff8200;
  color: #000;
  font-weight: 600;
}

.cli-intelli-item .cmd {
  white-space: nowrap;
}

.cli-intelli-item .desc {
  opacity: 0.72;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.cli-doc-card {
  width: 340px;
  padding: 10px 12px;
  background: #141414;
  border: 1px solid #3a3a3a;
  border-left: 3px solid #ff8200;
  border-radius: 6px;
  font-family: monospace;
  font-size: 12px;
  color: #e6e6e6;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.75);
}

.cli-doc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.cli-doc-title {
  color: #ff8200;
  font-weight: 700;
  font-size: 13px;
}

.cli-doc-link {
  color: #8ab4f8;
  text-decoration: none;
  font-size: 11px;
}

.cli-doc-link:hover {
  text-decoration: underline;
}

.cli-doc-usage {
  background: #0b0b0b;
  border: 1px solid #2a2a2a;
  border-radius: 4px;
  padding: 4px 7px;
  color: #ffd180;
  margin-bottom: 6px;
  word-break: break-word;
}

.cli-doc-desc {
  line-height: 1.4;
  color: #cccccc;
}

.cli-doc-example {
  margin-top: 6px;
  padding-top: 6px;
  border-top: 1px solid #262626;
  color: #9ccc65;
  font-size: 11.5px;
}
</style>