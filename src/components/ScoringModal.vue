<script setup lang="ts">
import { ref } from 'vue';
import { gameStore } from '../store';

const isCorrection = ref(false);

const handleAward = (index: number, isCorrect: boolean) => {
    const keepOpen = isCorrection.value;

    gameStore.awardPoints(index, isCorrect, isCorrection.value);
    isCorrection.value = false;

    if (!keepOpen) gameStore.closeModal();
};

const closeModal = () => {
    isCorrection.value = false;
    gameStore.closeModal();
};
</script>

<template>
    <div
        v-if="gameStore.state.pendingPoints !== null"
        class="modal-overlay"
        @click.self="closeModal()"
    >
        <div
            class="modal-content"
            :class="{ 'correction-mode-active': isCorrection }"
        >
            <header class="modal-header">
                <div class="points-badge">
                    {{
                        gameStore.state.pendingPoints === 5000
                            ? 'Final Jeopardy'
                            : gameStore.state.pendingPoints
                    }}
                </div>
            </header>

            <div class="player-list">
                <div
                    v-for="(player, index) in gameStore.state.players"
                    :key="player.id"
                    class="player-card-row"
                >
                    <button
                        class="action-zone minus-btn"
                        @click="handleAward(index, false)"
                    >
                        <span class="symbol">{{
                            isCorrection ? '↺' : '✕'
                        }}</span>
                    </button>

                    <div class="player-info-center">
                        <span class="name">{{ player.name }}</span>
                        <span class="current-total">{{
                            player.totalScore
                        }}</span>
                    </div>

                    <button
                        class="action-zone plus-btn"
                        @click="handleAward(index, true)"
                    >
                        <span class="symbol">{{
                            isCorrection ? '↺' : '✓'
                        }}</span>
                    </button>
                </div>
            </div>

            <div class="footer-actions">
                <div class="mode-selector">
                    <button
                        class="mode-btn"
                        :class="{ active: !isCorrection }"
                        @click="isCorrection = false"
                    >
                        STANDARD
                    </button>
                    <button
                        class="mode-btn"
                        :class="{ active: isCorrection }"
                        @click="isCorrection = true"
                    >
                        CORRECTION
                    </button>
                </div>

                <button class="cancel-btn" @click="closeModal()">
                    DISMISS
                </button>
            </div>
        </div>
    </div>
</template>

<style scoped>
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.85);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 20px;
}

.modal-content {
    width: 100%;
    max-width: 500px;
    background: #121212;
    border-radius: 24px;
    overflow: hidden;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
    transition: border-color 0.3s ease;
}

.modal-header {
    padding: 2.5rem 1rem;
    text-align: center;
}

.points-badge {
    font-family: 'Saira Extra Condensed', sans-serif;
    font-size: 4rem;
    font-weight: 900;
    color: #f8d90e;
    line-height: 1;
}

.instruction {
    color: #777;
    font-size: 1.1rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    transition: color 0.3s;
}

.player-list {
    padding: 0 1rem;
}

.player-card-row {
    display: flex;
    align-items: center;
    gap: 12px;
    height: 100px;
    margin-bottom: 16px;
    padding: 0 8px;
}

.action-zone {
    flex: 1;
    height: 100%;
    border: none;
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition:
        transform 0.1s,
        filter 0.2s;
}

.minus-btn {
    background-color: #ef4444;
}

.plus-btn {
    background-color: #22c55e;
}

.minus-btn:active,
.plus-btn:active {
    transform: scale(0.95);
    filter: brightness(0.8);
}

.player-info-center {
    flex: 1.2;
    display: flex;
    flex-direction: column;
    text-align: center;
    justify-content: center;
    min-width: 100px;
}

.symbol {
    font-size: 2.2rem;
    font-weight: 900;
    color: white;
}

.name {
    font-weight: 800;
    font-size: 1.6rem;
    color: #fff;
    text-transform: uppercase;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.current-total {
    font-size: 1.4rem;
    color: #888;
    font-weight: bold;
}

.correction-mode-active {
    border-color: #f59e0b;
}

.footer-actions {
    display: flex;
    flex-direction: column;
    padding: 1.5rem;
    background: #0a0a0a;
    border-top: 1px solid #222;
    gap: 1rem;
}

.mode-selector {
    display: flex;
    background: #1a1a1a;
    padding: 4px;
    border-radius: 12px;
    border: 1px solid #333;
}

.mode-btn {
    flex: 1;
    border: none;
    padding: 12px 0;
    border-radius: 8px;
    background: transparent;
    color: #555;
    font-weight: 900;
    font-size: 1rem;
    letter-spacing: 1px;
    cursor: pointer;
    transition: all 0.2s ease;
    text-transform: uppercase;
}

.mode-btn.active:first-child {
    background: #333;
    color: #fff;
}

.mode-btn.active:last-child {
    background: #f59e0b;
    color: #000;
}

.cancel-btn {
    width: 100%;
    padding: 1rem;
    background: transparent;
    color: #444;
    font-weight: bold;
    letter-spacing: 1px;
    border: none;
    cursor: pointer;
    font-size: 1rem;
}

.cancel-btn:active {
    color: #888;
}
</style>
