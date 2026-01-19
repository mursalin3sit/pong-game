<template>
  <div class="pong-container">
    <canvas ref="canvasRef" width="800" height="400" class="pong-canvas"></canvas>
    <div class="scoreboard">
      <span>Player: {{ playerScore }}</span>
      <span>AI: {{ aiScore }}</span>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, onMounted, onUnmounted, ref } from "vue";

interface Ball {
  x: number;
  y: number;
  radius: number;
  speedX: number;
  speedY: number;
}

interface Paddle {
  x: number;
  y: number;
  width: number;
  height: number;
  speed: number;
}

export default defineComponent({
  name: "PongGame",
  setup() {
    const canvasRef = ref<HTMLCanvasElement | null>(null);
    let ctx: CanvasRenderingContext2D | null = null;

    const player: Paddle = { x: 20, y: 160, width: 10, height: 80, speed: 5 };
    const ai: Paddle = { x: 770, y: 160, width: 10, height: 80, speed: 4 };
    const ball: Ball = { x: 400, y: 200, radius: 8, speedX: 4, speedY: 4 };

    const playerScore = ref(0);
    const aiScore = ref(0);

    let animationFrameId: number;

    const keys = {
      ArrowUp: false,
      ArrowDown: false,
    };

    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === "ArrowUp") keys.ArrowUp = true;
      if (e.key === "ArrowDown") keys.ArrowDown = true;
    };

    const handleKeyUp = (e: KeyboardEvent) => {
      if (e.key === "ArrowUp") keys.ArrowUp = false;
      if (e.key === "ArrowDown") keys.ArrowDown = false;
    };

    const resetBall = () => {
      ball.x = 400;
      ball.y = 200;
      ball.speedX = 4 * (Math.random() > 0.5 ? 1 : -1);
      ball.speedY = 4 * (Math.random() > 0.5 ? 1 : -1);
    };

    const update = () => {
      if (keys.ArrowUp) player.y -= player.speed;
      if (keys.ArrowDown) player.y += player.speed;

      player.y = Math.max(0, Math.min(player.y, 400 - player.height));

      if (ai.y + ai.height / 2 < ball.y) ai.y += ai.speed;
      else ai.y -= ai.speed;

      ai.y = Math.max(0, Math.min(ai.y, 400 - ai.height));

      ball.x += ball.speedX;
      ball.y += ball.speedY;

      if (ball.y - ball.radius <= 0 || ball.y + ball.radius >= 400) {
        ball.speedY = -ball.speedY;
      }

      const collide = (p: Paddle) =>
        ball.x - ball.radius < p.x + p.width &&
        ball.x + ball.radius > p.x &&
        ball.y - ball.radius < p.y + p.height &&
        ball.y + ball.radius > p.y;

      if (collide(player)) ball.speedX = Math.abs(ball.speedX);
      if (collide(ai)) ball.speedX = -Math.abs(ball.speedX);

      if (ball.x - ball.radius <= 0) {
        aiScore.value += 1;
        resetBall();
      } else if (ball.x + ball.radius >= 800) {
        playerScore.value += 1;
        resetBall();
      }
    };

    const draw = () => {
      if (!ctx) return;

      ctx.fillStyle = "#000";
      ctx.fillRect(0, 0, 800, 400);

      ctx.fillStyle = "#fff";
      ctx.fillRect(player.x, player.y, player.width, player.height);
      ctx.fillRect(ai.x, ai.y, ai.width, ai.height);

      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fillStyle = "#fff";
      ctx.fill();
      ctx.closePath();

      ctx.strokeStyle = "#fff";
      ctx.setLineDash([5, 5]);
      ctx.beginPath();
      ctx.moveTo(400, 0);
      ctx.lineTo(400, 400);
      ctx.stroke();
      ctx.setLineDash([]);
    };

    const gameLoop = () => {
      update();
      draw();
      animationFrameId = requestAnimationFrame(gameLoop);
    };

    onMounted(() => {
      if (canvasRef.value) {
        ctx = canvasRef.value.getContext("2d");
        window.addEventListener("keydown", handleKeyDown);
        window.addEventListener("keyup", handleKeyUp);
        gameLoop();
      }
    });

    onUnmounted(() => {
      window.removeEventListener("keydown", handleKeyDown);
      window.removeEventListener("keyup", handleKeyUp);
      cancelAnimationFrame(animationFrameId);
    });

    return { canvasRef, playerScore, aiScore };
  },
});
</script>

<style scoped>
.pong-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  user-select: none;
}

.pong-canvas {
  border: 2px solid #fff;
  background-color: #000;
}

.scoreboard {
  margin-top: 10px;
  color: #fff;
  font-size: 18px;
  display: flex;
  justify-content: space-between;
  width: 200px;
}
</style>
