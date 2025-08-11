# wave-trigger
wave trigger esp32s3 pcm5210 sdcard
// wave_player.c
// ============================================================================
// - Pemutar WAV hybrid (RAM samples + streaming) dengan polyphony yang bisa diubah
//   saat runtime (default 32, max 32).
// - Mendukung WAV PCM 8-bit (unsigned), 16-bit, 24-bit (signed 24-bit LE).
// - Mixer dioptimalkan untuk low-latency:
//     * accumulator int32 per channel per sample
//     * buffer alokasi di MALLOC_CAP_INTERNAL
//     * block size kecil (configurable) untuk latensi rendah
// - EQ 3-band (Bass/Mid/Treble) menggunakan esp-dsp biquad,
//   dapat di-set runtime via wave_player_set_eq()
// - Headroom default -6 dB dan soft limiter untuk mencegah pecah
// - Opsi output 24-bit ke I2S atau downconvert 24->16 (OUTPUT_24BIT_TO_I2S)
// - API: wave_player_init(), wave_player_set_polyphony(), play_ram_sample(), play_stream(),
//        hybrid_mixer_step_and_write(), wave_player_deinit(), dll.
// ============================================================================
