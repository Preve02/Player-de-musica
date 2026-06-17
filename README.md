import threading
import time
import os
import ctypes 
from collections import deque

# ==========================================
# 1. ESTRUTURAS DE DADOS
# ==========================================

class PlaybackQueue:
    def __init__(self): self.queue = deque()
    def enqueue(self, song): self.queue.append(song)
    def dequeue(self): return self.queue.popleft() if self.queue else None
    def is_empty(self): return len(self.queue) == 0

class HistoryStack:
    def __init__(self): self.stack = []
    def push(self, song): self.stack.append(song)
    def pop(self): return self.stack.pop() if self.stack else None

class Playlist:
    def __init__(self, nome):
        self.nome = nome
        self.musicas = [] 

    def adicionar(self, musica): self.musicas.append(musica)
    def remover(self, indice):
        if 0 <= indice < len(self.musicas): return self.musicas.pop(indice)
        return None
    def mover(self, antigo, novo):
        if 0 <= antigo < len(self.musicas) and 0 <= novo < len(self.musicas):
            self.musicas.insert(novo, self.musicas.pop(antigo))
            return True
        return False
    def listar(self):
        if not self.musicas: print("  -> Playlist vazia.")
        for i, m in enumerate(self.musicas): print(f"  [{i}] - {m['title']}")

# ==========================================
# 2. GERENCIADOR DE BIBLIOTECA
# ==========================================

class LibraryManager:
    def __init__(self):
        self.songs = {}
        self.base_dir = os.path.dirname(os.path.abspath(__file__))
        self.scan_local_folder() 

    def scan_local_folder(self):
        files = [f for f in os.listdir(self.base_dir) if f.endswith('.mp3')]
        for i, file in enumerate(files):
            song_id = str(i + 1)
            full_path = os.path.join(self.base_dir, file)
            title = file.replace('.mp3', '') 
            self.songs[song_id] = {"id": song_id, "title": title, "path": full_path}

# ==========================================
# 3. CORE DO PLAYER (COM TIMER DE MINUTAGEM)
# ==========================================

class AudioPlayer:
    _instance = None
    def __new__(cls):
        if cls._instance is None: cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self):
        if hasattr(self, '_initialized'): return
        self.current_song = None
        self._initialized = True

    def play(self, song):
        self.stop() 
        self.current_song = song
        try:
            caminho_absoluto = song['path']
            ctypes.windll.winmm.mciSendStringW(f'open "{caminho_absoluto}" type mpegvideo alias som_atual', None, 0, None)
            ctypes.windll.winmm.mciSendStringW('play som_atual', None, 0, None)
            print(f"\n▶️ Tocando agora: {song['title']}")
        except Exception as e:
            print(f"\n❌ Erro ao tocar: {e}")

    def pause(self): ctypes.windll.winmm.mciSendStringW('pause som_atual', None, 0, None)
    def unpause(self): ctypes.windll.winmm.mciSendStringW('resume som_atual', None, 0, None)
    def stop(self):
        ctypes.windll.winmm.mciSendStringW('stop som_atual', None, 0, None)
        ctypes.windll.winmm.mciSendStringW('close som_atual', None, 0, None)
        self.current_song = None

    def obter_minutagem(self):
        """Retorna uma string formatada com o tempo atual e total (Ex: 01:23 / 03:45)"""
        if not self.current_song:
            return ""
        
        # Cria buffers de texto para receber as respostas do Windows
        buffer_pos = ctypes.create_string_buffer(64)
        buffer_dur = ctypes.create_string_buffer(64)
        
        # Pede a posição e a duração total em milissegundos
        ctypes.windll.winmm.mciSendStringA(b"status som_atual position", buffer_pos, 64, None)
        ctypes.windll.winmm.mciSendStringA(b"status som_atual length", buffer_dur, 64, None)
        
        try:
            pos_ms = int(buffer_pos.value) if buffer_pos.value else 0
            dur_ms = int(buffer_dur.value) if buffer_dur.value else 0
            
            # Converte milissegundos para segundos totais
            pos_seg = pos_ms // 1000
            dur_seg = dur_ms // 1000
            
            # Formata em Minutos:Segundos
            atual_min, atual_seg = divmod(pos_seg, 60)
            total_min, total_seg = divmod(dur_seg, 60)
            
            return f"⏱️ Tempo: {atual_min:02d}:{atual_seg:02d} / {total_min:02d}:{total_seg:02d}"
        except:
            return "⏱️ Tempo: --:-- / --:--"

# ==========================================
# 4. CONTROLADOR E MENU
# ==========================================
if __name__ == "__main__":
    library = LibraryManager()
    player = AudioPlayer()
    queue = PlaybackQueue()
    history = HistoryStack()
    playlists_salvas = {}
    
    if not library.songs:
        print("\n⚠️ ERRO: NENHUMA MÚSICA MP3 ENCONTRADA NA PASTA!")
        exit()

    for song in library.songs.values():
        queue.enqueue(song)

    print("\n" + "="*50)
    print("🎵 SOUNDWAVE PLAYER - MÚSICAS CARREGADAS 🎵")
    for s in library.songs.values(): print(f" - {s['title']}")
    print("="*50)

    # Thread 1: Inicia a primeira música
    def iniciar_player():
        musica = queue.dequeue()
        if musica: player.play(musica)
    threading.Thread(target=iniciar_player, daemon=True).start()

    # Thread 2 (NOVA): Mostra o reloginho atualizando na tela de fundo
    def atualizar_relogio_em_segundo_plano():
        while True:
            time.sleep(1)
            if player.current_song:
                # Pega o tempo formatado e joga na tela de forma limpa
                tempo_str = player.obter_minutagem()
                # Imprime discretamente sem quebrar a linha de digitação do usuário
                print(f"\r{tempo_str}", end="", flush=True)

    threading.Thread(target=atualizar_relogio_em_segundo_plano, daemon=True).start()

    # LOOP PRINCIPAL DO MENU
    while True:
        time.sleep(0.2) 
        print("\n\n[MENU PRINCIPAL]")
        print("1: Pausar | 2: Continuar | 3: Próxima | 4: Anterior")
        print("5: 🎧 GERENCIAR PLAYLISTS (Criar, Editar, Tocar)")
        print("0: Sair")
        opcao = input("Escolha uma opção: ")

        if opcao == '1': player.pause()
        elif opcao == '2': player.unpause()
        elif opcao == '3': 
            if player.current_song: history.push(player.current_song)
            proxima = queue.dequeue()
            if proxima: player.play(proxima)
            else: print("\n⚠️ Fila vazia!")
        elif opcao == '4': 
            anterior = history.pop() 
            if anterior:
                if player.current_song: queue.queue.appendleft(player.current_song) 
                player.play(anterior)
            else: print("\n⚠️ Histórico vazio!")
                
        elif opcao == '5':
            while True:
                print("\n" + "-"*35)
                print("🎧 MENU DE PLAYLISTS")
                print("[1] CRIAR uma nova Playlist")
                print("[2] EDITAR Playlist")
                print("[3] TOCAR uma Playlist")
                print("[0] Voltar")
                op_pl = input("Escolha: ")
                
                if op_pl == '1':
                    nome = input("-> Nome da playlist: ")
                    if nome:
                        playlists_salvas[nome] = Playlist(nome)
                        print(f"✅ Playlist '{nome}' criada!")
                elif op_pl == '2':
                    if not playlists_salvas: print("❌ Crie uma playlist primeiro."); continue
                    nome = input("-> Nome da playlist para EDITAR: ")
                    if nome in playlists_salvas:
                        pl = playlists_salvas[nome]
                        while True:
                            print(f"\n--- Editando: {nome} ---")
                            pl.listar()
                            print("\n[1] Add Música | [2] Remover | [3] Mudar Ordem | [0] Voltar")
                            op_ed = input("Ação: ")
                            if op_ed == '1':
                                for k, v in library.songs.items(): print(f"ID [{k}]: {v['title']}")
                                id_add = input("-> ID da música: ")
                                if id_add in library.songs: pl.adicionar(library.songs[id_add]); print("✅ Adicionada!")
                            elif op_ed == '2':
                                try:
                                    idx = int(input("-> Número para remover: "))
                                    if pl.remover(idx): print("✅ Removida.")
                                except: print("❌ Inválido.")
                            elif op_ed == '3':
                                try:
                                    idx1 = int(input("-> Posição atual: "))
                                    idx2 = int(input("-> Nova posição: "))
                                    if pl.mover(idx1, idx2): print("✅ Ordem atualizada!")
                                except: print("❌ Erro.")
                            elif op_ed == '0': break
                elif op_pl == '3':
                    if not playlists_salvas: print("❌ Nenhuma playlist."); continue
                    nome = input("-> Nome da playlist para TOCAR: ")
                    if nome in playlists_salvas and playlists_salvas[nome].musicas:
                        queue.queue.clear()
                        for m in playlists_salvas[nome].musicas: queue.enqueue(m)
                        proxima = queue.dequeue()
                        if proxima: player.play(proxima)
                        break
                elif op_pl == '0': break
        elif opcao == '0':
            player.stop()
            print("\nEncerrando o SoundWave...")
            break
