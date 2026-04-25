local tick = tick or os.clock or function()
	return 0;
end;
spawn(function()
	local math_max = math.max;
	local math_min = math.min;
	local math_abs = math.abs;
	local math_sqrt = math.sqrt;
	local table_insert = table.insert;
	local table_sort = table.sort;
	local ipairs = ipairs;
	local pairs = pairs;
	local string_sub = string.sub;
	local string_byte = string.byte;
	local tonumber = tonumber;
	local tostring = tostring;
	local A1, H1, A8, H8 = 91, 98, 21, 28;
	local N, E, S, W = -10, 1, 10, -1;
	local NE, NW, SE, SW = N + E, N + W, S + E, S + W;
	local DIRECTIONS = {P={N,(N + N),(N + W),(N + E)},N={(N + N + E),(E + N + E),(E + S + E),(S + S + E),(S + S + W),(W + S + W),(W + N + W),(N + N + W)},B={NE,SE,SW,NW},R={N,E,S,W},Q={N,E,S,W,NE,SE,SW,NW},K={N,E,S,W,NE,SE,SW,NW}};
	local INITIAL_BOARD = table.concat({"         \n","         \n"," rnbqkbnr\n"," pppppppp\n"," ........\n"," ........\n"," ........\n"," ........\n"," PPPPPPPP\n"," RNBQKBNR\n","         \n","         \n"});
	local PIECE_CHARS = "PNBRQKpnbrqk";
	local OFF_BOARD_SPACE = " ";
	local OFF_BOARD_NEWLINE = "\n";
	local PIECE_VALUES = {P=100,N=280,B=320,R=479,Q=929,K=60000};
	local PST_PAWN = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,500,500,500,500,500,500,500,500,0,0,350,370,390,390,390,390,370,350,0,0,190,210,230,230,230,230,210,190,0,0,120,140,160,170,170,160,140,120,0,0,105,115,130,140,140,130,115,105,0,0,95,105,115,120,120,115,105,95,0,0,90,100,90,80,80,90,100,90,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_KNIGHT = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,214,227,205,205,270,225,222,210,0,0,277,274,380,244,284,342,276,266,0,0,285,330,281,340,340,307,330,278,0,0,290,300,320,317,313,320,290,285,0,0,279,285,311,301,302,315,282,280,0,0,262,290,293,302,298,295,291,266,0,0,257,265,282,260,262,280,257,260,0,0,206,257,254,256,261,245,258,211,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_BISHOP = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,261,242,238,244,297,213,283,270,0,0,309,340,355,278,281,351,322,298,0,0,311,359,288,361,372,310,348,306,0,0,310,337,340,354,346,345,335,310,0,0,310,330,337,343,337,336,320,310,0,0,334,345,344,335,328,345,340,335,0,0,339,340,331,326,327,326,340,336,0,0,313,322,305,308,306,305,310,310,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_ROOK = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,514,508,512,483,516,512,535,529,0,0,534,508,535,546,534,541,513,539,0,0,498,514,507,512,524,506,504,494,0,0,479,484,495,492,497,475,470,473,0,0,451,444,463,458,466,450,433,449,0,0,437,451,437,454,454,444,453,433,0,0,426,441,448,453,450,436,435,426,0,0,449,455,461,484,477,461,448,447,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_QUEEN = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,935,930,921,825,998,953,1017,955,0,0,943,961,989,919,949,1005,986,953,0,0,927,972,961,989,1001,992,972,931,0,0,930,913,951,946,954,949,916,923,0,0,915,914,927,924,928,919,909,907,0,0,899,923,916,918,913,918,913,902,0,0,893,911,929,910,914,914,908,891,0,0,890,899,898,916,898,893,895,887,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_KING = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,60004,60054,60047,59901,59901,60060,60083,59938,0,0,59968,60010,60055,60056,60056,60055,60010,60003,0,0,59938,60012,59943,60044,59933,60028,60037,59969,0,0,59945,60050,60011,59996,59981,60013,60000,59951,0,0,59945,59957,59948,59972,59949,59953,59992,59950,0,0,59953,59958,59957,59921,59936,59968,59971,59968,0,0,59996,60003,59986,59950,59943,59982,60013,60004,0,0,60017,60030,59997,59986,60006,59999,60040,60018,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST_EG_KING = {[0]=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,59936,59974,59955,59944,59944,59955,59974,59936,0,0,59979,60014,60012,60004,60004,60012,60014,59979,0,0,59982,60025,60029,60023,60023,60029,60025,59982,0,0,59976,60022,60033,60039,60039,60033,60022,59976,0,0,59966,60011,60028,60039,60039,60028,60011,59966,0,0,59952,59995,60011,60020,60020,60011,59995,59952,0,0,59940,59973,59987,59994,59994,59987,59973,59940,0,0,59913,59943,59958,59964,59964,59958,59943,59913,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
	local PST = {P=PST_PAWN,N=PST_KNIGHT,B=PST_BISHOP,R=PST_ROOK,Q=PST_QUEEN,K=PST_KING};
	local function getPieceSquareValue(piece, index)
		local upperPiece = string.upper(piece);
		local pstTable = PST[upperPiece];
		if not pstTable then
			return 0;
		end
		if ((piece >= "a") and (piece <= "z")) then
			index = 119 - index;
		end
		return pstTable[index] or 0;
	end
	local PHASE_WEIGHTS = {P=0,N=1,B=1,R=2,Q=4,K=0};
	local MAX_PHASE = 24;
	local function getPiecePhaseWeight(piece)
		local upperPiece = string.upper(piece);
		return PHASE_WEIGHTS[upperPiece] or 0;
	end
	local function getPieceSquareValuesMGEG(piece, index)
		local upperPiece = string.upper(piece);
		local lookupIndex = index;
		if ((piece >= "a") and (piece <= "z")) then
			lookupIndex = 119 - index;
		end
		local pstTable = PST[upperPiece];
		if not pstTable then
			return 0, 0;
		end
		local mgValue = pstTable[lookupIndex] or 0;
		if (upperPiece == "K") then
			local egValue = PST_EG_KING[lookupIndex] or 0;
			return mgValue, egValue;
		end
		return mgValue, mgValue;
	end
	local MATE_LOWER = PIECE_VALUES.K - (10 * PIECE_VALUES.Q);
	local MATE_UPPER = PIECE_VALUES.K + (10 * PIECE_VALUES.Q);
	local function initZobrist()
		local zobrist = {};
		local seed = 42;
		local function lcg()
			seed = ((seed * 1103515245) + 12345) % 2147483648;
			return seed;
		end
		local pieces = "PNBRQKpnbrqk. \n";
		for i = 1, #pieces do
			local piece = string.sub(pieces, i, i);
			zobrist[piece] = {};
			for square = 0, 119 do
				zobrist[piece][square] = lcg();
			end
		end
		zobrist.wc_q = lcg();
		zobrist.wc_k = lcg();
		zobrist.bc_q = lcg();
		zobrist.bc_k = lcg();
		return zobrist;
	end
	local ZOBRIST = initZobrist();
	local function calculateZobristHash(board, wc, bc, ep, kp)
		local hash = 0;
		for i = 0, 119 do
			local piece = board[i];
			if ((piece ~= ".") and (piece ~= " ") and (piece ~= "\n")) then
				hash = bit32.bxor(hash, ZOBRIST[piece][i]);
			end
		end
		if (wc and wc[1]) then
			hash = bit32.bxor(hash, ZOBRIST.wc_q);
		end
		if (wc and wc[2]) then
			hash = bit32.bxor(hash, ZOBRIST.wc_k);
		end
		if (bc and bc[1]) then
			hash = bit32.bxor(hash, ZOBRIST.bc_q);
		end
		if (bc and bc[2]) then
			hash = bit32.bxor(hash, ZOBRIST.bc_k);
		end
		if (ep and (ep ~= 0)) then
			hash = bit32.bxor(hash, ZOBRIST['P'][ep]);
		end
		if (kp and (kp ~= 0)) then
			hash = bit32.bxor(hash, ZOBRIST['K'][kp]);
		end
		return hash;
	end
	local function stringToBoard(boardStr)
		local board = {};
		for i = 0, 119 do
			board[i] = string.sub(boardStr, i + 1, i + 1);
		end
		return board;
	end
	local function boardToString(board)
		local chars = {};
		for i = 0, 119 do
			chars[i + 1] = board[i];
		end
		return table.concat(chars);
	end
	local function cloneBoard(board)
		local newBoard = {};
		for i = 0, 119 do
			newBoard[i] = board[i];
		end
		return newBoard;
	end
	local function isOnBoard(board, index)
		if ((index < 0) or (index > 119)) then
			return false;
		end
		local char = board[index];
		return (char ~= OFF_BOARD_SPACE) and (char ~= OFF_BOARD_NEWLINE);
	end
	local function isEmpty(board, index)
		return board[index] == ".";
	end
	local function isWhitePiece(char)
		return (char >= "A") and (char <= "Z");
	end
	local function isBlackPiece(char)
		return (char >= "a") and (char <= "z");
	end
	local function isEnemyPiece(board, index, weAreWhite)
		local char = board[index];
		if weAreWhite then
			return isBlackPiece(char);
		else
			return isWhitePiece(char);
		end
	end
	local function isFriendlyPiece(board, index, weAreWhite)
		local char = board[index];
		if weAreWhite then
			return isWhitePiece(char);
		else
			return isBlackPiece(char);
		end
	end
	local ORIGIN_X = 1004;
	local ORIGIN_Z = 4;
	local TILE_SIZE = 4;
	local Y_HEIGHT = 4;
	local function indexToFileRank(index)
		local row = math.floor(index / 10);
		local col = index % 10;
		if ((row < 2) or (row > 9) or (col < 1) or (col > 8)) then
			return nil, nil;
		end
		local file = col;
		local rank = 10 - row;
		return file, rank;
	end
	local function fileRankToIndex(file, rank)
		local row = 10 - rank;
		local col = file;
		return (row * 10) + col;
	end
	local function indexToWorldPos(index)
		local file, rank = indexToFileRank(index);
		if not file then
			return nil;
		end
		local xIndex = 9 - file;
		local zIndex = rank;
		local worldX = ORIGIN_X + ((xIndex - 1) * TILE_SIZE);
		local worldZ = ORIGIN_Z + ((zIndex - 1) * TILE_SIZE);
		return Vector3.new(worldX, Y_HEIGHT, worldZ);
	end
	local function worldPosToIndex(pos)
		local xIndex = math.floor(((pos.X - ORIGIN_X) / TILE_SIZE) + 0.5) + 1;
		local zIndex = math.floor(((pos.Z - ORIGIN_Z) / TILE_SIZE) + 0.5) + 1;
		local file = 9 - xIndex;
		local rank = zIndex;
		if ((file < 1) or (file > 8) or (rank < 1) or (rank > 8)) then
			return nil;
		end
		return fileRankToIndex(file, rank);
	end
	local function indexToAlgebraic(index)
		local file, rank = indexToFileRank(index);
		if not file then
			return nil;
		end
		local fileChar = string.char((string.byte("a") + file) - 1);
		return fileChar .. tostring(rank);
	end
	local function algebraicToIndex(notation)
		local fileChar = string.sub(notation, 1, 1);
		local rankChar = string.sub(notation, 2, 2);
		local file = (string.byte(fileChar) - string.byte("a")) + 1;
		local rank = tonumber(rankChar);
		return fileRankToIndex(file, rank);
	end
	local function printBoard(board)
		print("\n--- Board State (Sunfish 120-index) ---");
		print("    a b c d e f g h");
		print("  +-----------------+");
		for rank = 8, 1, -1 do
			local line = rank .. " | ";
			for file = 1, 8 do
				local index = fileRankToIndex(file, rank);
				line = line .. board[index] .. " ";
			end
			line = line .. "| " .. rank;
			print(line);
		end
		print("  +-----------------+");
		print("    a b c d e f g h");
		print("------------------------------------");
	end
	local function getBoardHash(board)
		local hash = {};
		for rank = 8, 1, -1 do
			for file = 1, 8 do
				local index = fileRankToIndex(file, rank);
				table.insert(hash, board[index]);
			end
		end
		return table.concat(hash);
	end
	local Position = {};
	Position.__index = Position;
	Position.new = function(board, score, wc, bc, ep, kp, hash, mg_score, eg_score, phase)
		local self = setmetatable({}, Position);
		self.board = board;
		self.score = score or 0;
		self.mg_score = mg_score or 0;
		self.eg_score = eg_score or 0;
		self.phase = phase or MAX_PHASE;
		self.wc = wc or {true,true};
		self.bc = bc or {true,true};
		self.ep = ep or 0;
		self.kp = kp or 0;
		self.hash = hash or calculateZobristHash(board, wc, bc, ep, kp);
		return self;
	end;
	Position.getTaperedScore = function(self)
		local p = self.phase;
		if (p > MAX_PHASE) then
			p = MAX_PHASE;
		elseif (p < 0) then
			p = 0;
		end
		return math.floor(((self.mg_score * p) + (self.eg_score * (MAX_PHASE - p))) / MAX_PHASE);
	end;
	Position.initial = function()
		local board = stringToBoard(INITIAL_BOARD);
		local mg_score = 0;
		local eg_score = 0;
		local phase = 0;
		for i = 0, 119 do
			local piece = board[i];
			if isWhitePiece(piece) then
				local mg, eg = getPieceSquareValuesMGEG(piece, i);
				mg_score = mg_score + mg;
				eg_score = eg_score + eg;
				phase = phase + getPiecePhaseWeight(piece);
			elseif isBlackPiece(piece) then
				local mg, eg = getPieceSquareValuesMGEG(piece, i);
				mg_score = mg_score - mg;
				eg_score = eg_score - eg;
				phase = phase + getPiecePhaseWeight(piece);
			end
		end
		local score = math.floor(((mg_score * phase) + (eg_score * (MAX_PHASE - phase))) / MAX_PHASE);
		return Position.new(board, score, {true,true}, {true,true}, 0, 0, nil, mg_score, eg_score, phase);
	end;
	Position.rotate = function(self, nullmove)
		local newBoard = {};
		for i = 0, 119 do
			local piece = self.board[119 - i];
			if ((piece >= "A") and (piece <= "Z")) then
				newBoard[i] = string.lower(piece);
			elseif ((piece >= "a") and (piece <= "z")) then
				newBoard[i] = string.upper(piece);
			else
				newBoard[i] = piece;
			end
		end
		local newEp = 0;
		local newKp = 0;
		if not nullmove then
			if (self.ep ~= 0) then
				newEp = 119 - self.ep;
			end
			if (self.kp ~= 0) then
				newKp = 119 - self.kp;
			end
		end
		return Position.new(newBoard, -self.score, self.bc, self.wc, newEp, newKp, nil, -self.mg_score, -self.eg_score, self.phase);
	end;
	Position.value = function(self, move)
		local i, j, prom = move.i, move.j, move.prom;
		local p = self.board[i];
		local q = self.board[j];
		if (not p or not ((p >= "A") and (p <= "Z"))) then
			return 0;
		end
		if not PST[p] then
			return 0;
		end
		local score = PST[p][j] - PST[p][i];
		if ((q >= "a") and (q <= "z")) then
			local upperQ = string.upper(q);
			score = score + PST[upperQ][119 - j];
		end
		if ((self.kp ~= 0) and (math.abs(j - self.kp) < 2)) then
			score = score + PST['K'][119 - j];
		end
		if ((p == "K") and (math.abs(i - j) == 2)) then
			local rookEnd = math.floor((i + j) / 2);
			local rookStart = ((j < i) and A1) or H1;
			score = (score + PST['R'][rookEnd]) - PST['R'][rookStart];
		end
		if (p == "P") then
			if ((j >= A8) and (j <= H8)) then
				score = (score + PST[prom][j]) - PST['P'][j];
			end
			if (j == self.ep) then
				score = score + PST['P'][119 - (j + S)];
			end
		end
		return score;
	end;
	Position.valuePeSTO = function(self, move)
		local i, j, prom = move.i, move.j, move.prom;
		local p = self.board[i];
		local q = self.board[j];
		if (not p or not ((p >= "A") and (p <= "Z"))) then
			return 0, 0, 0;
		end
		local mg_from, eg_from = getPieceSquareValuesMGEG(p, i);
		local mg_to, eg_to = getPieceSquareValuesMGEG(p, j);
		local mg_delta = mg_to - mg_from;
		local eg_delta = eg_to - eg_from;
		local phase_delta = 0;
		if ((q >= "a") and (q <= "z")) then
			local cap_mg, cap_eg = getPieceSquareValuesMGEG(q, j);
			mg_delta = mg_delta + cap_mg;
			eg_delta = eg_delta + cap_eg;
			phase_delta = phase_delta - getPiecePhaseWeight(q);
			if (q ~= "p") then
				local currentScore = self.score;
				if (currentScore > 100) then
					mg_delta = mg_delta + 50;
				elseif (currentScore < -100) then
					mg_delta = mg_delta - 40;
				end
			end
		end
		if ((self.kp ~= 0) and (math.abs(j - self.kp) < 2)) then
			local kp_mg, kp_eg = getPieceSquareValuesMGEG("K", 119 - j);
			mg_delta = mg_delta + kp_mg;
			eg_delta = eg_delta + kp_eg;
		end
		if ((p == "K") and (math.abs(i - j) == 2)) then
			local rookEnd = math.floor((i + j) / 2);
			local rookStart = ((j < i) and 91) or 98;
			local rook_mg_from, rook_eg_from = getPieceSquareValuesMGEG("R", rookStart);
			local rook_mg_to, rook_eg_to = getPieceSquareValuesMGEG("R", rookEnd);
			mg_delta = (mg_delta + rook_mg_to) - rook_mg_from;
			eg_delta = (eg_delta + rook_eg_to) - rook_eg_from;
			mg_delta = mg_delta + 60;
		end
		if (p == "P") then
			if ((j >= 21) and (j <= 28)) then
				local prom_mg, prom_eg = getPieceSquareValuesMGEG(prom, j);
				local pawn_mg, pawn_eg = getPieceSquareValuesMGEG("P", j);
				mg_delta = (mg_delta + prom_mg) - pawn_mg;
				eg_delta = (eg_delta + prom_eg) - pawn_eg;
				phase_delta = phase_delta + getPiecePhaseWeight(prom);
			end
			if ((j == 64) or (j == 65) or (j == 54) or (j == 55)) then
				mg_delta = mg_delta + 25;
			end
			local rank = math.floor(j / 10);
			if (rank <= 5) then
				local file = j % 10;
				local isPassed = true;
				for checkRank = 2, rank - 1 do
					local checkIdx = (checkRank * 10) + file;
					if (self.board[checkIdx] == "p") then
						isPassed = false;
						break;
					end
					if ((file > 1) and (self.board[checkIdx - 1] == "p")) then
						isPassed = false;
						break;
					end
					if ((file < 8) and (self.board[checkIdx + 1] == "p")) then
						isPassed = false;
						break;
					end
				end
				if isPassed then
					if (rank == 4) then
						eg_delta = eg_delta + 50;
					elseif (rank == 3) then
						eg_delta = eg_delta + 180;
					elseif (rank == 2) then
						eg_delta = eg_delta + 300;
					end
				end
			end
		end
		if (p == "K") then
			if (self.phase > 10) then
				local file = j % 10;
				local isOpen = true;
				for r = 2, math.floor(j / 10) - 1 do
					if (self.board[(r * 10) + file] == "P") then
						isOpen = false;
						break;
					end
				end
				if isOpen then
					mg_delta = mg_delta - 40;
				end
			end
			if (self.phase < 10) then
				if ((j == 54) or (j == 55) or (j == 64) or (j == 65)) then
					eg_delta = eg_delta + 30;
				end
			end
		end
		return mg_delta, eg_delta, phase_delta;
	end;
	Position.move = function(self, move)
		local i, j, prom = move.i, move.j, move.prom;
		local p = self.board[i];
		local q = self.board[j];
		if (not p or not ((p >= "A") and (p <= "Z"))) then
			return Position.new(cloneBoard(self.board), self.score, self.wc, self.bc, self.ep, self.kp, nil, self.mg_score, self.eg_score, self.phase);
		end
		local newBoard = cloneBoard(self.board);
		local wc = {self.wc[1],self.wc[2]};
		local bc = {self.bc[1],self.bc[2]};
		local ep = 0;
		local kp = 0;
		local score = self.score + self:value(move);
		local mg_delta, eg_delta, phase_delta = self:valuePeSTO(move);
		local new_mg_score = self.mg_score + mg_delta;
		local new_eg_score = self.eg_score + eg_delta;
		local new_phase = math.max(0, self.phase + phase_delta);
		local hash = self.hash;
		if ((self.ep ~= 0) and ZOBRIST['P'] and ZOBRIST['P'][self.ep]) then
			hash = bit32.bxor(hash, ZOBRIST['P'][self.ep]);
		end
		if ((self.kp ~= 0) and ZOBRIST['K'] and ZOBRIST['K'][self.kp]) then
			hash = bit32.bxor(hash, ZOBRIST['K'][self.kp]);
		end
		if self.wc[1] then
			hash = bit32.bxor(hash, ZOBRIST.wc_q);
		end
		if self.wc[2] then
			hash = bit32.bxor(hash, ZOBRIST.wc_k);
		end
		if self.bc[1] then
			hash = bit32.bxor(hash, ZOBRIST.bc_q);
		end
		if self.bc[2] then
			hash = bit32.bxor(hash, ZOBRIST.bc_k);
		end
		if (ZOBRIST[p] and ZOBRIST[p][i]) then
			hash = bit32.bxor(hash, ZOBRIST[p][i]);
		end
		if ((q ~= ".") and ZOBRIST[q] and ZOBRIST[q][j]) then
			hash = bit32.bxor(hash, ZOBRIST[q][j]);
		end
		newBoard[j] = newBoard[i];
		newBoard[i] = ".";
		local finalPiece = newBoard[j];
		if (i == A1) then
			wc[1] = false;
		end
		if (i == H1) then
			wc[2] = false;
		end
		if (j == A8) then
			bc[1] = false;
		end
		if (j == H8) then
			bc[2] = false;
		end
		if (p == "K") then
			wc = {false,false};
			if (math.abs(j - i) == 2) then
				kp = math.floor((i + j) / 2);
				local rookFrom = ((j < i) and A1) or H1;
				if (ZOBRIST['R'] and ZOBRIST['R'][rookFrom] and ZOBRIST['R'][kp]) then
					hash = bit32.bxor(hash, ZOBRIST['R'][rookFrom]);
					hash = bit32.bxor(hash, ZOBRIST['R'][kp]);
				end
				newBoard[rookFrom] = ".";
				newBoard[kp] = "R";
			end
		end
		if (p == "P") then
			if ((j >= A8) and (j <= H8)) then
				newBoard[j] = prom;
				finalPiece = prom;
			end
			if ((j - i) == (2 * N)) then
				ep = i + N;
			end
			if ((j == self.ep) and (self.ep ~= 0)) then
				local captureSquare = j + S;
				if (ZOBRIST['p'] and ZOBRIST['p'][captureSquare]) then
					hash = bit32.bxor(hash, ZOBRIST['p'][captureSquare]);
				end
				newBoard[captureSquare] = ".";
			end
		end
		if (ZOBRIST[finalPiece] and ZOBRIST[finalPiece][j]) then
			hash = bit32.bxor(hash, ZOBRIST[finalPiece][j]);
		end
		if wc[1] then
			hash = bit32.bxor(hash, ZOBRIST.wc_q);
		end
		if wc[2] then
			hash = bit32.bxor(hash, ZOBRIST.wc_k);
		end
		if bc[1] then
			hash = bit32.bxor(hash, ZOBRIST.bc_q);
		end
		if bc[2] then
			hash = bit32.bxor(hash, ZOBRIST.bc_k);
		end
		if ((ep ~= 0) and ZOBRIST['P'] and ZOBRIST['P'][ep]) then
			hash = bit32.bxor(hash, ZOBRIST['P'][ep]);
		end
		if ((kp ~= 0) and ZOBRIST['K'] and ZOBRIST['K'][kp]) then
			hash = bit32.bxor(hash, ZOBRIST['K'][kp]);
		end
		local newPos = Position.new(newBoard, score, wc, bc, ep, kp, hash, new_mg_score, new_eg_score, new_phase);
		return newPos:rotate(false);
	end;
	Position.genMoves = function(self)
		local moves = {};
		for i = 0, 119 do
			local p = self.board[i];
			if ((p >= "A") and (p <= "Z")) then
				local dirs = DIRECTIONS[p];
				if dirs then
					for _, d in ipairs(dirs) do
						local j = i + d;
						while true do
							local q = self.board[j];
							if ((q == " ") or (q == "\n") or ((q >= "A") and (q <= "Z"))) then
								break;
							end
							local validPawnMove = true;
							if (p == "P") then
								if (((d == N) or (d == (N + N))) and (q ~= ".")) then
									validPawnMove = false;
								end
								if (validPawnMove and (d == (N + N))) then
									if ((i < (A1 + N)) or (self.board[i + N] ~= ".")) then
										validPawnMove = false;
									end
								end
								if (validPawnMove and ((d == (N + W)) or (d == (N + E)))) then
									if (q == ".") then
										local validEp = j == self.ep;
										local validKp = (j == self.kp) or (j == (self.kp - 1)) or (j == (self.kp + 1));
										if not (validEp or validKp) then
											validPawnMove = false;
										end
									end
								end
								if not validPawnMove then
									break;
								end
								if ((j >= A8) and (j <= H8)) then
									table.insert(moves, {i=i,j=j,prom="N"});
									table.insert(moves, {i=i,j=j,prom="B"});
									table.insert(moves, {i=i,j=j,prom="R"});
									table.insert(moves, {i=i,j=j,prom="Q"});
									break;
								end
							end
							table.insert(moves, {i=i,j=j,prom=""});
							if ((p == "P") or (p == "N") or (p == "K")) then
								break;
							end
							if ((q >= "a") and (q <= "z")) then
								break;
							end
							if ((i == A1) and (self.board[j + E] == "K") and self.wc[1]) then
								table.insert(moves, {i=(j + E),j=(j + W),prom=""});
							end
							if ((i == H1) and (self.board[j + W] == "K") and self.wc[2]) then
								table.insert(moves, {i=(j + W),j=(j + E),prom=""});
							end
							j = j + d;
						end
					end
				end
			end
		end
		return moves;
	end;
	Position.nullmove = function(self)
		return self:rotate(true);
	end;
	Position.print = function(self)
		printBoard(self.board);
		print("Score: " .. self.score .. " (Tapered: " .. self:getTaperedScore() .. ")");
		print("MG Score: " .. self.mg_score .. " | EG Score: " .. self.eg_score .. " | Phase: " .. self.phase .. "/" .. MAX_PHASE);
		print("White castling: " .. ((self.wc[1] and "Q") or "-") .. ((self.wc[2] and "K") or "-"));
		print("Black castling: " .. ((self.bc[1] and "q") or "-") .. ((self.bc[2] and "k") or "-"));
		print("En passant: " .. (((self.ep ~= 0) and indexToAlgebraic(self.ep)) or "-"));
		print("King passant: " .. (((self.kp ~= 0) and indexToAlgebraic(self.kp)) or "-"));
	end;
	Position.getFEN = function(self, isWhiteTurn)
		local fen = "";
		local emptyCount = 0;
		for rank = 8, 1, -1 do
			for file = 1, 8 do
				local idx = fileRankToIndex(file, rank);
				local piece = self.board[idx];
				if (piece == ".") then
					emptyCount = emptyCount + 1;
				else
					if (emptyCount > 0) then
						fen = fen .. emptyCount;
						emptyCount = 0;
					end
					fen = fen .. piece;
				end
			end
			if (emptyCount > 0) then
				fen = fen .. emptyCount;
				emptyCount = 0;
			end
			if (rank > 1) then
				fen = fen .. "/";
			end
		end
		fen = fen .. " ";
		fen = fen .. ((isWhiteTurn and "w") or "b");
		fen = fen .. " ";
		local castling = "";
		if self.wc[2] then
			castling = castling .. "K";
		end
		if self.wc[1] then
			castling = castling .. "Q";
		end
		if self.bc[2] then
			castling = castling .. "k";
		end
		if self.bc[1] then
			castling = castling .. "q";
		end
		if (castling == "") then
			castling = "-";
		end
		fen = fen .. castling .. " ";
		if (self.ep ~= 0) then
			fen = fen .. indexToAlgebraic(self.ep);
		else
			fen = fen .. "-";
		end
		fen = fen .. " 0 1";
		return fen;
	end;
	local HttpService = game:GetService("HttpService");
	local BACKUP_BOOK = {["rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq -"]={move={i=85,j=65,prom=""},name="Start Position"},["rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq -"]={move={i=35,j=55,prom=""},name="King's Pawn Game"},["rnbqkbnr/pppppppp/8/8/3P4/8/PPP1PPPP/RNBQKBNR b KQkq -"]={move={i=34,j=54,prom=""},name="Queen's Pawn Game"}};
	local function uciToMove(uci)
		local from = algebraicToIndex(string.sub(uci, 1, 2));
		local to = algebraicToIndex(string.sub(uci, 3, 4));
		local prom = "";
		if (#uci > 4) then
			prom = string.upper(string.sub(uci, 5, 5));
		end
		return {i=from,j=to,prom=prom};
	end
	local function fetchURL(url)
		if request then
			local success, response = pcall(function()
				return request({Url=url,Method="GET"});
			end);
			if (success and response) then
				return ((type(response) == "table") and response.Body) or response;
			end
		end
		return game:HttpGet(url);
	end
	local function urlEncode(str)
		if not str then
			return "";
		end
		str = string.gsub(str, "([^%w%-%.%_%~])", function(c)
			return string.format("%%%02X", string.byte(c));
		end);
		return str;
	end
	local function getCloudBookMove(fen)
		local cleanFen = string.match(fen, "^([%S]+%s[wb]%s[%S]+%s[%S]+)") or fen;
		local encodedFen = urlEncode(cleanFen);
		local url = "https://explorer.lichess.ovh/masters?fen=" .. encodedFen;
		local success, responseBody = pcall(function()
			return fetchURL(url);
		end);
		if (not success or not responseBody) then
			return nil, nil;
		end
		local decodeSuccess, data = pcall(function()
			return HttpService:JSONDecode(responseBody);
		end);
		if (not decodeSuccess or not data or not data.moves) then
			return nil, nil;
		end
		local openingName = nil;
		if (data.opening and data.opening.name) then
			openingName = data.opening.name;
		end
		if (#data.moves > 0) then
			local candidates = {};
			local totalWeight = 0;
			for i = 1, math.min(3, #data.moves) do
				local m = data.moves[i];
				local weight = (m.white or 0) + (m.draws or 0) + (m.black or 0);
				if (weight > 0) then
					table.insert(candidates, {move=m.uci,weight=weight});
					totalWeight = totalWeight + weight;
				end
			end
			if (totalWeight == 0) then
				return nil, nil;
			end
			local pick = math.random() * totalWeight;
			local current = 0;
			for _, cand in ipairs(candidates) do
				current = current + cand.weight;
				if (current >= pick) then
					print("[Cloud Book] Playing GM move: " .. cand.move .. " (" .. (openingName or "Unknown") .. ")");
					return uciToMove(cand.move), openingName;
				end
			end
			if candidates[1] then
				return uciToMove(candidates[1].move), openingName;
			end
		end
		return nil, nil;
	end
	local function getBookMove(pos, isWhiteTurn)
		local fen = pos:getFEN(isWhiteTurn);
		local cloudMove, cloudName = getCloudBookMove(fen);
		if cloudMove then
			return cloudMove, cloudName;
		end
		local cleanFen = string.match(fen, "^([%S]+%s[wb]%s[%S]+%s[%S]+)") or fen;
		local backupEntry = BACKUP_BOOK[cleanFen];
		if backupEntry then
			print("[Backup Book] Playing local move");
			return backupEntry.move, backupEntry.name;
		end
		return nil, nil;
	end
	local QS = 20;
	local QS_A = 40;
	local EVAL_ROUGHNESS = 10;
	local TT_EXACT = 0;
	local TT_ALPHA = 1;
	local TT_BETA = 2;
	local function TTEntry(score, flag, depth, move)
		return {score=score,flag=flag,depth=depth,move=move};
	end
	local Searcher = {};
	Searcher.__index = Searcher;
	Searcher.new = function()
		local self = setmetatable({}, Searcher);
		self.tt = {};
		self.history = {};
		self.history_heuristic = {};
		self.killers = {};
		self.nodes = 0;
		return self;
	end;
	local function hashPosition(pos)
		return pos.hash;
	end
	local function makeTTKey(pos)
		return pos.hash;
	end
	local function makePosKey(pos)
		return pos.hash;
	end
	local function inlineCheckDetect(board, kingIdx, attackerIsWhite)
		if not kingIdx then
			return false;
		end
		local pawnChar = (attackerIsWhite and "P") or "p";
		local pawnDir = (attackerIsWhite and 10) or -10;
		if ((board[(kingIdx + pawnDir) - 1] == pawnChar) or (board[kingIdx + pawnDir + 1] == pawnChar)) then
			return true;
		end
		local knightChar = (attackerIsWhite and "N") or "n";
		local knightOffsets = {-21,-19,-12,-8,8,12,19,21};
		for _, off in ipairs(knightOffsets) do
			if (board[kingIdx + off] == knightChar) then
				return true;
			end
		end
		local enemyKing = (attackerIsWhite and "K") or "k";
		local kingOffsets = {-11,-10,-9,-1,1,9,10,11};
		for _, off in ipairs(kingOffsets) do
			if (board[kingIdx + off] == enemyKing) then
				return true;
			end
		end
		local rookChar = (attackerIsWhite and "R") or "r";
		local queenChar = (attackerIsWhite and "Q") or "q";
		local orthDirs = {-10,10,-1,1};
		for _, d in ipairs(orthDirs) do
			local sq = kingIdx + d;
			while true do
				local p = board[sq];
				if ((p == " ") or (p == "\n")) then
					break;
				end
				if (p ~= ".") then
					if ((p == rookChar) or (p == queenChar)) then
						return true;
					end
					break;
				end
				sq = sq + d;
			end
		end
		local bishopChar = (attackerIsWhite and "B") or "b";
		local diagDirs = {-11,-9,9,11};
		for _, d in ipairs(diagDirs) do
			local sq = kingIdx + d;
			while true do
				local p = board[sq];
				if ((p == " ") or (p == "\n")) then
					break;
				end
				if (p ~= ".") then
					if ((p == bishopChar) or (p == queenChar)) then
						return true;
					end
					break;
				end
				sq = sq + d;
			end
		end
		return false;
	end
	Searcher.qsearch = function(self, pos, alpha, beta)
		self.nodes = self.nodes + 1;
		if ((self.nodes % 4096) == 0) then
			wait(0.001);
		end
		local standPat = pos.score;
		if (standPat >= beta) then
			return beta;
		end
		if (standPat > alpha) then
			alpha = standPat;
		end
		local moves = pos:genMoves();
		local scoredMoves = {};
		local VICTIM_SCORES = {P=1,N=2,B=2,R=3,Q=4,K=5,p=1,n=2,b=2,r=3,q=4,k=5};
		for _, move in ipairs(moves) do
			local target = pos.board[move.j];
			local isCapture = target ~= ".";
			local isPromotion = move.prom ~= "";
			if (isCapture or isPromotion) then
				local val = pos:value(move);
				if ((standPat + val + 150) > alpha) then
					local sortScore = val;
					if isCapture then
						local attacker = pos.board[move.i];
						local victimScore = VICTIM_SCORES[target] or 0;
						local attackerScore = VICTIM_SCORES[attacker] or 0;
						sortScore = sortScore + ((victimScore * 10) - attackerScore) + 10000;
					end
					if isPromotion then
						sortScore = sortScore + 20000;
					end
					table.insert(scoredMoves, {move=move,val=sortScore});
				end
			end
		end
		table.sort(scoredMoves, function(a, b)
			return a.val > b.val;
		end);
		for _, sm in ipairs(scoredMoves) do
			local newPos = pos:move(sm.move);
			local score = -self:qsearch(newPos, -beta, -alpha);
			if (score >= beta) then
				return beta;
			end
			if (score > alpha) then
				alpha = score;
			end
		end
		return alpha;
	end;
	Searcher.pvs = function(self, pos, alpha, beta, depth, canNull)
		self.nodes = self.nodes + 1;
		if ((self.nodes % 4096) == 0) then
			wait(0.001);
		end
		if (self.history[pos.hash] and (self.history[pos.hash] >= 2)) then
			return 0;
		end
		if (depth <= 0) then
			return self:qsearch(pos, alpha, beta);
		end
		if (pos.score <= -MATE_LOWER) then
			return -MATE_UPPER;
		end
		local ttKey = makeTTKey(pos);
		local ttEntry = self.tt[ttKey];
		local ttMove = nil;
		if (ttEntry and (ttEntry.depth >= depth)) then
			if (ttEntry.flag == TT_EXACT) then
				return ttEntry.score;
			elseif ((ttEntry.flag == TT_ALPHA) and (ttEntry.score <= alpha)) then
				return alpha;
			elseif ((ttEntry.flag == TT_BETA) and (ttEntry.score >= beta)) then
				return beta;
			end
		end
		if ttEntry then
			ttMove = ttEntry.move;
		end
		local inCheck = false;
		for idx = 21, 98 do
			if (pos.board[idx] == "K") then
				inCheck = inlineCheckDetect(pos.board, idx, false);
				break;
			end
		end
		if inCheck then
			depth = depth + 1;
		end
		if ((depth == 1) and not inCheck and not ttMove) then
			local futilityMargin = 350;
			if ((pos.score + futilityMargin) < alpha) then
				return self:qsearch(pos, alpha, beta);
			end
		end
		if (canNull and (depth >= 3) and not inCheck and (math.abs(beta) < MATE_LOWER) and (pos.score >= beta)) then
			local R = 2;
			if (depth > 6) then
				R = 3;
			end
			local nullScore = -self:pvs(pos:nullmove(), -beta, -beta + 1, (depth - R) - 1, false);
			if (nullScore >= beta) then
				return beta;
			end
		end
		local moves = pos:genMoves();
		local scoredMoves = {};
		local killer1 = self.killers[depth] and self.killers[depth][1];
		local VICTIM_SCORES = {P=1,N=2,B=2,R=3,Q=4,K=5,p=1,n=2,b=2,r=3,q=4,k=5};
		for _, move in ipairs(moves) do
			local sortScore = 0;
			local target = pos.board[move.j];
			local isCapture = target ~= ".";
			if (ttMove and (move.i == ttMove.i) and (move.j == ttMove.j)) then
				sortScore = 1000000;
			elseif isCapture then
				local victim = VICTIM_SCORES[target] or 0;
				local attacker = VICTIM_SCORES[pos.board[move.i]] or 0;
				sortScore = 100000 + ((victim * 10) - attacker);
			elseif (killer1 and (move.i == killer1.i) and (move.j == killer1.j)) then
				sortScore = 90000;
			elseif (self.history_heuristic[move.i] and self.history_heuristic[move.i][move.j]) then
				sortScore = self.history_heuristic[move.i][move.j];
			else
				sortScore = pos:value(move);
			end
			table.insert(scoredMoves, {move=move,sort=sortScore});
		end
		table.sort(scoredMoves, function(a, b)
			return a.sort > b.sort;
		end);
		local bestMove = nil;
		local bestScore = -MATE_UPPER;
		local originalAlpha = alpha;
		for i, sm in ipairs(scoredMoves) do
			local move = sm.move;
			local newPos = pos:move(move);
			self.history[newPos.hash] = (self.history[newPos.hash] or 0) + 1;
			local score;
			if (i == 1) then
				score = -self:pvs(newPos, -beta, -alpha, depth - 1, true);
			else
				local reduce = 0;
				if ((depth >= 3) and (i > 4) and not inCheck and (pos.board[move.j] == ".")) then
					reduce = 1;
				end
				score = -self:pvs(newPos, -alpha - 1, -alpha, (depth - 1) - reduce, true);
				if ((score > alpha) and ((score < beta) or (reduce > 0))) then
					score = -self:pvs(newPos, -beta, -alpha, depth - 1, true);
				end
			end
			self.history[newPos.hash] = self.history[newPos.hash] - 1;
			if (self.history[newPos.hash] <= 0) then
				self.history[newPos.hash] = nil;
			end
			if (score > bestScore) then
				bestScore = score;
				bestMove = move;
				if (score > alpha) then
					alpha = score;
					if (alpha >= beta) then
						if (pos.board[move.j] == ".") then
							if not self.killers[depth] then
								self.killers[depth] = {};
							end
							self.killers[depth][1] = move;
							if not self.history_heuristic[move.i] then
								self.history_heuristic[move.i] = {};
							end
							self.history_heuristic[move.i][move.j] = (self.history_heuristic[move.i][move.j] or 0) + (depth * depth);
						end
						break;
					end
				end
			end
		end
		if not bestMove then
			if inCheck then
				return -MATE_UPPER + depth;
			else
				return 0;
			end
		end
		local flag = TT_EXACT;
		if (bestScore <= originalAlpha) then
			flag = TT_ALPHA;
		elseif (bestScore >= beta) then
			flag = TT_BETA;
		end
		self.tt[ttKey] = TTEntry(bestScore, flag, depth, bestMove);
		return bestScore;
	end;
	Searcher.search = function(self, pos, maxDepth, historyPositions)
		self.nodes = 0;
		self.killers = {};
		self.history = {};
		if historyPositions then
			for hash, count in pairs(historyPositions) do
				self.history[hash] = count;
			end
		end
		self.history[pos.hash] = (self.history[pos.hash] or 0) + 1;
		local ttSize = 0;
		for _ in pairs(self.tt) do
			ttSize = ttSize + 1;
			if (ttSize > 100000) then
				break;
			end
		end
		if (ttSize > 100000) then
			self.tt = {};
		end
		local bestMove = nil;
		local bestScore = 0;
		for depth = 1, maxDepth do
			local alpha, beta;
			local ASPIRATION_WINDOW = 50;
			if ((depth > 1) and (math.abs(bestScore) < (MATE_LOWER - 1000))) then
				alpha = bestScore - ASPIRATION_WINDOW;
				beta = bestScore + ASPIRATION_WINDOW;
			else
				alpha = -MATE_LOWER;
				beta = MATE_LOWER;
			end
			local score = self:pvs(pos, alpha, beta, depth, false);
			if ((score <= alpha) or (score >= beta)) then
				score = self:pvs(pos, -MATE_LOWER, MATE_LOWER, depth, false);
			end
			bestScore = score;
			local entry = self.tt[makeTTKey(pos)];
			if (entry and entry.move) then
				bestMove = entry.move;
			end
			wait(0.001);
			if (math.abs(bestScore) >= (MATE_LOWER - 1000)) then
				break;
			end
		end
		return bestMove, bestScore, maxDepth;
	end;
	Searcher.findBestMove = function(self, pos, depth)
		depth = depth or 4;
		local bestMove, bestScore = self:search(pos, depth, nil);
		return bestMove, bestScore;
	end;
	local currentBoard = stringToBoard(INITIAL_BOARD);
	local function validateBoardSetup()
		print("[Phase 1] Validating board setup...");
		local corners = {{A8,"r","a8"},{H8,"r","h8"},{A1,"R","a1"},{H1,"R","h1"}};
		print("  A8 (index " .. A8 .. "): " .. currentBoard[A8] .. " (expected: r)");
		print("  H8 (index " .. H8 .. "): " .. currentBoard[H8] .. " (expected: r)");
		print("  A1 (index " .. A1 .. "): " .. currentBoard[A1] .. " (expected: R)");
		print("  H1 (index " .. H1 .. "): " .. currentBoard[H1] .. " (expected: R)");
		local e8 = fileRankToIndex(5, 8);
		local e1 = fileRankToIndex(5, 1);
		print("  E8 (index " .. e8 .. "): " .. currentBoard[e8] .. " (expected: k)");
		print("  E1 (index " .. e1 .. "): " .. currentBoard[e1] .. " (expected: K)");
		local e4 = fileRankToIndex(5, 4);
		print("  E4 (index " .. e4 .. "): '" .. currentBoard[e4] .. "' (expected: '.')");
		local offBoard1 = 0;
		local offBoard2 = 119;
		print("  Index 0 (off-board): '" .. currentBoard[offBoard1] .. "' is on-board: " .. tostring(isOnBoard(currentBoard, offBoard1)));
		print("  Index 119 (off-board): '" .. currentBoard[offBoard2] .. "' is on-board: " .. tostring(isOnBoard(currentBoard, offBoard2)));
		print("\n  Coordinate conversion tests:");
		local testIndex = fileRankToIndex(5, 4);
		local testFile, testRank = indexToFileRank(testIndex);
		print("    e4 -> index " .. testIndex .. " -> file " .. testFile .. ", rank " .. testRank);
		print("    e4 algebraic: " .. indexToAlgebraic(testIndex));
		print("    'e4' to index: " .. algebraicToIndex("e4"));
		print("\n  Piece-Square Table (PST) validation:");
		local e2 = fileRankToIndex(5, 2);
		local whitePawnE2 = getPieceSquareValue("P", e2);
		print("    White pawn on e2 (index " .. e2 .. "): " .. whitePawnE2 .. " (base 100 + positional)");
		local whitePawnE4 = getPieceSquareValue("P", e4);
		print("    White pawn on e4 (index " .. e4 .. "): " .. whitePawnE4 .. " (should be > e2 value)");
		local g1 = fileRankToIndex(7, 1);
		local whiteKnightG1 = getPieceSquareValue("N", g1);
		print("    White knight on g1 (index " .. g1 .. "): " .. whiteKnightG1);
		local f3 = fileRankToIndex(6, 3);
		local whiteKnightF3 = getPieceSquareValue("N", f3);
		print("    White knight on f3 (index " .. f3 .. "): " .. whiteKnightF3 .. " (should be > g1 value)");
		local e7 = fileRankToIndex(5, 7);
		local blackPawnE7 = getPieceSquareValue("p", e7);
		print("    Black pawn on e7 (index " .. e7 .. "): " .. blackPawnE7 .. " (mirrored lookup)");
		local whiteKingE1 = getPieceSquareValue("K", e1);
		print("    White king on e1 (index " .. e1 .. "): " .. whiteKingE1);
		local whiteKingG1 = getPieceSquareValue("K", g1);
		print("    White king on g1 (index " .. g1 .. "): " .. whiteKingG1);
		print("\n  Mate detection constants:");
		print("    MATE_LOWER: " .. MATE_LOWER);
		print("    MATE_UPPER: " .. MATE_UPPER);
		print("\n  Movement direction tests:");
		print("    Pawn directions: " .. #DIRECTIONS.P .. " (expected: 4)");
		print("    Knight directions: " .. #DIRECTIONS.N .. " (expected: 8)");
		print("    Bishop directions: " .. #DIRECTIONS.B .. " (expected: 4)");
		print("    Rook directions: " .. #DIRECTIONS.R .. " (expected: 4)");
		print("    Queen directions: " .. #DIRECTIONS.Q .. " (expected: 8)");
		print("    King directions: " .. #DIRECTIONS.K .. " (expected: 8)");
		print("\n[Phase 1] Board and PST validation complete.\n");
	end
	local function validatePositionClass()
		print("[Phase 2] Validating Position class...");
		local pos = Position.initial();
		print("\n  Initial position created.");
		print("  Initial score: " .. pos.score .. " (Tapered: " .. pos:getTaperedScore() .. ")");
		print("  MG Score: " .. pos.mg_score .. " | EG Score: " .. pos.eg_score .. " | Phase: " .. pos.phase .. "/" .. MAX_PHASE);
		print("  White castling rights: " .. ((pos.wc[1] and "Q") or "-") .. ((pos.wc[2] and "K") or "-"));
		print("  Black castling rights: " .. ((pos.bc[1] and "q") or "-") .. ((pos.bc[2] and "k") or "-"));
		print("\n  FEN Generator Test:");
		local startFEN = pos:getFEN(true);
		local expectedFEN = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1";
		print("    Generated: " .. startFEN);
		print("    Expected:  " .. expectedFEN);
		if (startFEN == expectedFEN) then
			print("    STATUS: PASSED - FEN matches expected!");
		else
			print("    STATUS: FAILED - FEN mismatch!");
		end
		local moves = pos:genMoves();
		print("\n  Move generation test:");
		print("    Total moves from starting position: " .. #moves .. " (expected: 20)");
		local pawnMoves = 0;
		local knightMoves = 0;
		for _, move in ipairs(moves) do
			local piece = pos.board[move.i];
			if (piece == "P") then
				pawnMoves = pawnMoves + 1;
			elseif (piece == "N") then
				knightMoves = knightMoves + 1;
			end
		end
		print("    Pawn moves: " .. pawnMoves .. " (expected: 16)");
		print("    Knight moves: " .. knightMoves .. " (expected: 4)");
		local e2 = fileRankToIndex(5, 2);
		local e4 = fileRankToIndex(5, 4);
		local testMove = {i=e2,j=e4,prom=""};
		print("\n  Move execution test (e2-e4):");
		print("    Before move:");
		print("      e2 piece: " .. pos.board[e2]);
		print("      e4 piece: " .. pos.board[e4]);
		local newPos = pos:move(testMove);
		print("    After move (rotated for black's turn):");
		print("      Score (from black's perspective): " .. newPos.score);
		local expectedEp = 119 - fileRankToIndex(5, 3);
		print("    En passant square: " .. (((newPos.ep ~= 0) and newPos.ep) or "none"));
		local mirroredE4 = 119 - e4;
		print("    Rotated e4 (now black's perspective): " .. newPos.board[mirroredE4]);
		local movesAfterE4 = newPos:genMoves();
		print("\n  Moves after 1.e4 (for black):");
		print("    Total moves: " .. #movesAfterE4 .. " (expected: 20)");
		print("\n  Rotate function test:");
		local rotated = pos:rotate(false);
		print("    Original score: " .. pos.score);
		print("    Rotated score: " .. rotated.score .. " (should be negated)");
		local a1_original = pos.board[A1];
		local a8_rotated = rotated.board[A8];
		print("    Original A1: " .. a1_original .. " (expected: R)");
		print("    Rotated A8: " .. a8_rotated .. " (expected: r, lowercase)");
		print("\n  Nullmove test:");
		local nullPos = pos:nullmove();
		print("    Nullmove clears ep: " .. (((nullPos.ep == 0) and "yes") or "no"));
		print("    Nullmove clears kp: " .. (((nullPos.kp == 0) and "yes") or "no"));
		print("\n[Phase 2] Position class validation complete.\n");
	end
	local function validateSearcher()
		print("[Phase 3] Validating Searcher class...");
		local pos = Position.initial();
		local searcher = Searcher.new();
		print("  Searcher created.");
		local hash1 = hashPosition(pos);
		local hash2 = hashPosition(pos);
		print("\n  Hash function test:");
		print("    Hash value: " .. tostring(hash1));
		print("    Hashes match: " .. (((hash1 == hash2) and "yes") or "no"));
		local e2 = fileRankToIndex(5, 2);
		local e4 = fileRankToIndex(5, 4);
		local testMove = {i=e2,j=e4,prom=""};
		local newPos = pos:move(testMove);
		local hash3 = hashPosition(newPos);
		print("    Hash changes after move: " .. (((hash1 ~= hash3) and "yes") or "no"));
		print("\n  Search test (depth 2):");
		local startTime = (os.clock and os.clock()) or 0;
		local bestMove, bestScore = searcher:findBestMove(pos, 2);
		local endTime = (os.clock and os.clock()) or 0;
		if bestMove then
			local fromSq = indexToAlgebraic(bestMove.i);
			local toSq = indexToAlgebraic(bestMove.j);
			print("    Best move: " .. fromSq .. " -> " .. toSq);
			print("    Score: " .. bestScore);
			print("    Nodes searched: " .. searcher.nodes);
			if (endTime > startTime) then
				print("    Time: " .. string.format("%.3f", endTime - startTime) .. "s");
			end
		else
			print("    No move found (unexpected)");
		end
		print("\n  Search test (depth 3):");
		searcher = Searcher.new();
		startTime = (os.clock and os.clock()) or 0;
		bestMove, bestScore = searcher:findBestMove(pos, 3);
		endTime = (os.clock and os.clock()) or 0;
		if bestMove then
			local fromSq = indexToAlgebraic(bestMove.i);
			local toSq = indexToAlgebraic(bestMove.j);
			print("    Best move: " .. fromSq .. " -> " .. toSq);
			print("    Score: " .. bestScore);
			print("    Nodes searched: " .. searcher.nodes);
			if (endTime > startTime) then
				print("    Time: " .. string.format("%.3f", endTime - startTime) .. "s");
			end
		else
			print("    No move found (unexpected)");
		end
		print("\n  Transposition table test:");
		local ttEntries = 0;
		if searcher.tt then
			for _ in pairs(searcher.tt) do
				ttEntries = ttEntries + 1;
			end
		end
		print("    TT entries (unified): " .. ttEntries);
		print("\n[Phase 3] Searcher validation complete.\n");
	end
	validateBoardSetup();
	validatePositionClass();
	validateSearcher();
	printBoard(currentBoard);
	local Workspace = game:GetService("Workspace");
	local Camera = Workspace.CurrentCamera;
	local CONFIG = {IS_WHITE_TEAM=true,SEARCH_DEPTH=3,MAX_SEARCH_TIME=5,SCAN_INTERVAL=0.001,STABILITY_DELAY=0.01,ESP_UPDATE_INTERVAL=0.001,SHOW_DEBUG=true};
	QS = 20;
	QS_A = 40;
	EVAL_ROUGHNESS = 10;
	local PIECE_DATABASE = {};
	local COLOR_TOLERANCE = 0.1;
	local PIECE_NAMES_MAP = {Pawn="p",Knight="n",Bishop="b",Rook="r",Queen="q",King="k"};
	local function getMeshIdNumber(id)
		if not id then
			return "";
		end
		return string.match(id, "%d+") or "";
	end
	local function areColorsSimilar(c1, c2)
		if (not c1 or not c2) then
			return false;
		end
		local rDiff = math.abs(c1.R - c2.R);
		local gDiff = math.abs(c1.G - c2.G);
		local bDiff = math.abs(c1.B - c2.B);
		return (rDiff < COLOR_TOLERANCE) and (gDiff < COLOR_TOLERANCE) and (bDiff < COLOR_TOLERANCE);
	end
	local function scrapeAssets()
		print("[Scraper] Skipped. Using Workspace Order Logic (Breakthrough v4).");
		PIECE_DATABASE = {};
	end
	local moveLine = Drawing.new("Line");
	moveLine.Thickness = 4;
	moveLine.Color = Color3.fromRGB(0, 255, 0);
	moveLine.Transparency = 1;
	moveLine.Visible = false;
	local startCircle = Drawing.new("Circle");
	startCircle.Radius = 12;
	startCircle.Color = Color3.fromRGB(0, 255, 0);
	startCircle.Filled = false;
	startCircle.Thickness = 3;
	startCircle.Visible = false;
	local endCircle = Drawing.new("Circle");
	endCircle.Radius = 10;
	endCircle.Color = Color3.fromRGB(255, 0, 0);
	endCircle.Filled = true;
	endCircle.Visible = false;
	local Style = {Window={StartPos=Vector2.new(100, 300),Size=Vector2.new(200, 165),Title="wabi sabi chess"},Colors={Background=Color3.fromRGB(12, 12, 12),Header=Color3.fromRGB(20, 20, 20),Border=Color3.fromRGB(45, 45, 45),TextMain=Color3.fromRGB(235, 235, 235),TextDim=Color3.fromRGB(160, 160, 160),Status={Idle=Color3.fromRGB(200, 200, 200),Active=Color3.fromRGB(160, 225, 60),Searching=Color3.fromRGB(100, 180, 255),Warning=Color3.fromRGB(255, 200, 100),Error=Color3.fromRGB(255, 60, 60)},Button={Background=Color3.fromRGB(30, 30, 30),BackgroundHover=Color3.fromRGB(45, 45, 45),Border=Color3.fromRGB(60, 60, 60),BorderHover=Color3.fromRGB(80, 80, 80)},Slider={Background=Color3.fromRGB(30, 30, 30),Fill=Color3.fromRGB(80, 180, 80),Knob=Color3.fromRGB(220, 220, 220),Label=Color3.fromRGB(180, 180, 180)}}};
	local UIState = {StatusText="IDLE",StatusColor=Style.Colors.Status.Idle,InfoText=""};
	local UserInterface = {Position=Style.Window.StartPos,Drag={IsDragging=false,StartMousePos=nil,StartWindowPos=nil},Elements={},Buttons={Side={Hovered=false},Refresh={Hovered=false}},Sliders={Depth={isDragging=false,value=3,min=1,max=8},Time={isDragging=false,value=5,min=2,max=10}}};
	local function createDrawing(drawingType, properties)
		local drawingObj = Drawing.new(drawingType);
		for property, value in pairs(properties) do
			drawingObj[property] = value;
		end
		return drawingObj;
	end
	local function getSafeMousePosition()
		local localPlayer = game:GetService("Players").LocalPlayer;
		if not localPlayer then
			return Vector2.new(0, 0);
		end
		local mouse = localPlayer:GetMouse();
		if not mouse then
			return Vector2.new(0, 0);
		end
		return Vector2.new(mouse.X, mouse.Y);
	end
	UserInterface.Initialize = function()
		local Elements = UserInterface.Elements;
		local Colors = Style.Colors;
		Elements.MainBackground = createDrawing("Square", {Filled=true,Color=Colors.Background,ZIndex=1});
		Elements.HeaderBackground = createDrawing("Square", {Filled=true,Color=Colors.Header,ZIndex=2});
		Elements.Border = createDrawing("Square", {Filled=false,Thickness=1,Color=Colors.Border,ZIndex=3});
		Elements.Divider = createDrawing("Square", {Filled=true,Color=Colors.Border,ZIndex=4});
		Elements.Title = createDrawing("Text", {Text=Style.Window.Title,Color=Colors.TextMain,Size=13,Outline=true,ZIndex=4,Center=false});
		Elements.Version = createDrawing("Text", {Text="",Color=Colors.TextDim,Size=13,Outline=true,ZIndex=4,Visible=false});
		Elements.StatusLabel = createDrawing("Text", {Text="Status:",Color=Colors.TextMain,Size=13,Outline=true,ZIndex=4});
		Elements.StatusValue = createDrawing("Text", {Text="IDLE",Color=Colors.Status.Idle,Size=13,Outline=true,ZIndex=4});
		Elements.InfoLine = createDrawing("Text", {Text="",Color=Colors.TextDim,Size=13,Outline=true,ZIndex=4});
		Elements.SideButtonBg = createDrawing("Square", {Filled=true,Color=Colors.Button.Background,ZIndex=2});
		Elements.SideButtonBorder = createDrawing("Square", {Filled=false,Thickness=1,Color=Colors.Button.Border,ZIndex=3});
		Elements.SideButtonText = createDrawing("Text", {Text="WHITE",Color=Colors.TextMain,Size=12,Outline=true,Center=true,ZIndex=4});
		Elements.RefreshButtonBg = createDrawing("Square", {Filled=true,Color=Colors.Button.Background,ZIndex=2});
		Elements.RefreshButtonBorder = createDrawing("Square", {Filled=false,Thickness=1,Color=Colors.Button.Border,ZIndex=3});
		Elements.RefreshButtonText = createDrawing("Text", {Text="REFRESH",Color=Color3.fromRGB(255, 180, 180),Size=12,Outline=true,Center=true,ZIndex=4});
		Elements.DepthLabel = createDrawing("Text", {Text="Depth:",Color=Colors.Slider.Label,Size=12,Outline=true,Center=false,ZIndex=4});
		Elements.DepthSliderBg = createDrawing("Square", {Filled=true,Color=Colors.Slider.Background,ZIndex=2});
		Elements.DepthSliderFill = createDrawing("Square", {Filled=true,Color=Colors.Slider.Fill,ZIndex=3});
		Elements.DepthSliderKnob = createDrawing("Square", {Filled=true,Color=Colors.Slider.Knob,ZIndex=4});
		Elements.DepthValue = createDrawing("Text", {Text="6",Color=Colors.TextMain,Size=12,Outline=true,Center=false,ZIndex=4});
		Elements.TimeLabel = createDrawing("Text", {Text="Time:",Color=Colors.Slider.Label,Size=12,Outline=true,Center=false,ZIndex=4});
		Elements.TimeSliderBg = createDrawing("Square", {Filled=true,Color=Colors.Slider.Background,ZIndex=2});
		Elements.TimeSliderFill = createDrawing("Square", {Filled=true,Color=Colors.Slider.Fill,ZIndex=3});
		Elements.TimeSliderKnob = createDrawing("Square", {Filled=true,Color=Colors.Slider.Knob,ZIndex=4});
		Elements.TimeValue = createDrawing("Text", {Text="2.0s",Color=Colors.TextMain,Size=12,Outline=true,Center=false,ZIndex=4});
		Elements.RGBSegments = {};
		for i = 1, 100 do
			local segment = createDrawing("Square", {Filled=true,ZIndex=5,Size=Vector2.new(2, 2)});
			table.insert(Elements.RGBSegments, segment);
		end
	end;
	UserInterface.Update = function()
		local pos = UserInterface.Position;
		local size = Style.Window.Size;
		local Elements = UserInterface.Elements;
		local Colors = Style.Colors;
		Elements.MainBackground.Position = pos;
		Elements.MainBackground.Size = size;
		Elements.MainBackground.Visible = true;
		Elements.HeaderBackground.Position = Vector2.new(pos.X, pos.Y + 2);
		Elements.HeaderBackground.Size = Vector2.new(size.X, 20);
		Elements.HeaderBackground.Visible = true;
		Elements.Border.Position = pos;
		Elements.Border.Size = size;
		Elements.Border.Visible = true;
		Elements.Divider.Position = Vector2.new(pos.X, pos.Y + 22);
		Elements.Divider.Size = Vector2.new(size.X, 1);
		Elements.Divider.Visible = true;
		Elements.Title.Position = Vector2.new(pos.X + 6, pos.Y + 4);
		Elements.Title.Visible = true;
		Elements.Version.Visible = false;
		local time = os.clock() * 2;
		for i, segment in ipairs(Elements.RGBSegments) do
			local offset = ((i - 1) / 100) * 6;
			local t = time + offset;
			local r = (math.sin(t) * 0.5) + 0.5;
			local g = (math.sin(t + 2.094) * 0.5) + 0.5;
			local b = (math.sin(t + 4.188) * 0.5) + 0.5;
			segment.Color = Color3.new(r, g, b);
			segment.Position = Vector2.new(pos.X + ((i - 1) * 2), pos.Y);
			segment.Visible = true;
		end
		local contentStartY = pos.Y + 28;
		Elements.StatusLabel.Position = Vector2.new(pos.X + 6, contentStartY);
		Elements.StatusLabel.Visible = true;
		Elements.StatusValue.Text = UIState.StatusText;
		Elements.StatusValue.Color = UIState.StatusColor;
		Elements.StatusValue.Position = Vector2.new(pos.X + 55, contentStartY);
		Elements.StatusValue.Center = false;
		Elements.StatusValue.Visible = true;
		Elements.InfoLine.Text = UIState.InfoText;
		Elements.InfoLine.Position = Vector2.new(pos.X + 6, contentStartY + 16);
		Elements.InfoLine.Visible = true;
		local sliderStartY = contentStartY + 36;
		local sliderBarWidth = 100;
		local sliderBarHeight = 4;
		local sliderLabelX = pos.X + 6;
		local sliderBarX = pos.X + 55;
		local depthSlider = UserInterface.Sliders.Depth;
		local depthPercent = (depthSlider.value - depthSlider.min) / (depthSlider.max - depthSlider.min);
		depthPercent = math.max(0, math.min(1, depthPercent));
		Elements.DepthLabel.Position = Vector2.new(sliderLabelX, sliderStartY);
		Elements.DepthLabel.Visible = true;
		Elements.DepthSliderBg.Position = Vector2.new(sliderBarX, sliderStartY + 5);
		Elements.DepthSliderBg.Size = Vector2.new(sliderBarWidth, sliderBarHeight);
		Elements.DepthSliderBg.Visible = true;
		Elements.DepthSliderFill.Position = Vector2.new(sliderBarX, sliderStartY + 5);
		Elements.DepthSliderFill.Size = Vector2.new(sliderBarWidth * depthPercent, sliderBarHeight);
		Elements.DepthSliderFill.Visible = true;
		Elements.DepthSliderKnob.Position = Vector2.new((sliderBarX + (sliderBarWidth * depthPercent)) - 3, sliderStartY + 2);
		Elements.DepthSliderKnob.Size = Vector2.new(6, 10);
		Elements.DepthSliderKnob.Visible = true;
		Elements.DepthValue.Position = Vector2.new(sliderBarX + sliderBarWidth + 8, sliderStartY);
		Elements.DepthValue.Text = tostring(math.floor(depthSlider.value));
		Elements.DepthValue.Visible = true;
		local timeSliderY = sliderStartY + 22;
		local timeSlider = UserInterface.Sliders.Time;
		local timePercent = (timeSlider.value - timeSlider.min) / (timeSlider.max - timeSlider.min);
		timePercent = math.max(0, math.min(1, timePercent));
		Elements.TimeLabel.Position = Vector2.new(sliderLabelX, timeSliderY);
		Elements.TimeLabel.Visible = true;
		Elements.TimeSliderBg.Position = Vector2.new(sliderBarX, timeSliderY + 5);
		Elements.TimeSliderBg.Size = Vector2.new(sliderBarWidth, sliderBarHeight);
		Elements.TimeSliderBg.Visible = true;
		Elements.TimeSliderFill.Position = Vector2.new(sliderBarX, timeSliderY + 5);
		Elements.TimeSliderFill.Size = Vector2.new(sliderBarWidth * timePercent, sliderBarHeight);
		Elements.TimeSliderFill.Visible = true;
		Elements.TimeSliderKnob.Position = Vector2.new((sliderBarX + (sliderBarWidth * timePercent)) - 3, timeSliderY + 2);
		Elements.TimeSliderKnob.Size = Vector2.new(6, 10);
		Elements.TimeSliderKnob.Visible = true;
		Elements.TimeValue.Position = Vector2.new(sliderBarX + sliderBarWidth + 8, timeSliderY);
		Elements.TimeValue.Text = string.format("%.1fs", timeSlider.value);
		Elements.TimeValue.Visible = true;
		local buttonY = (pos.Y + size.Y) - 24;
		local buttonWidth = size.X - 8;
		local buttonHeight = 18;
		Elements.SideButtonBg.Visible = false;
		Elements.SideButtonBorder.Visible = false;
		Elements.SideButtonText.Visible = false;
		local refreshX = pos.X + 4;
		Elements.RefreshButtonBg.Position = Vector2.new(refreshX, buttonY);
		Elements.RefreshButtonBg.Size = Vector2.new(buttonWidth, buttonHeight);
		Elements.RefreshButtonBg.Color = (UserInterface.Buttons.Refresh.Hovered and Colors.Button.BackgroundHover) or Colors.Button.Background;
		Elements.RefreshButtonBg.Visible = true;
		Elements.RefreshButtonBorder.Position = Vector2.new(refreshX, buttonY);
		Elements.RefreshButtonBorder.Size = Vector2.new(buttonWidth, buttonHeight);
		Elements.RefreshButtonBorder.Color = (UserInterface.Buttons.Refresh.Hovered and Colors.Button.BorderHover) or Colors.Button.Border;
		Elements.RefreshButtonBorder.Visible = true;
		Elements.RefreshButtonText.Position = Vector2.new(refreshX + (buttonWidth / 2), buttonY + 2);
		Elements.RefreshButtonText.Visible = true;
	end;
	UserInterface.GetButtonBounds = function()
		local pos = UserInterface.Position;
		local size = Style.Window.Size;
		local buttonY = (pos.Y + size.Y) - 24;
		local buttonWidth = size.X - 8;
		local buttonHeight = 18;
		local sliderStartY = pos.Y + 28 + 36;
		local sliderBarX = pos.X + 55;
		local sliderBarWidth = 100;
		local timeSliderY = sliderStartY + 22;
		return {Refresh={X1=(pos.X + 4),Y1=buttonY,X2=(pos.X + 4 + buttonWidth),Y2=(buttonY + buttonHeight)},Header={X1=pos.X,Y1=pos.Y,X2=(pos.X + size.X),Y2=(pos.Y + 25)},DepthSlider={X1=(sliderBarX - 5),Y1=(sliderStartY - 5),X2=(sliderBarX + sliderBarWidth + 5),Y2=(sliderStartY + 15)},TimeSlider={X1=(sliderBarX - 5),Y1=(timeSliderY - 5),X2=(sliderBarX + sliderBarWidth + 5),Y2=(timeSliderY + 15)}};
	end;
	UserInterface.Initialize();
	local function UpdateStatus(mainStatus, subStatus)
		UIState.StatusText = string.upper(mainStatus or "");
		if subStatus then
			UIState.InfoText = subStatus;
		else
			UIState.InfoText = "";
		end
		local statusLower = string.lower(mainStatus or "");
		if (string.find(statusLower, "best") or string.find(statusLower, "solved") or string.find(statusLower, "legal") or string.find(statusLower, "ready") or string.find(statusLower, "complete")) then
			UIState.StatusColor = Style.Colors.Status.Active;
		elseif (string.find(statusLower, "searching") or string.find(statusLower, "solving") or string.find(statusLower, "depth") or string.find(statusLower, "d%d")) then
			UIState.StatusColor = Style.Colors.Status.Searching;
		elseif (string.find(statusLower, "waiting") or string.find(statusLower, "stabiliz") or string.find(statusLower, "verif") or string.find(statusLower, "switch") or string.find(statusLower, "refresh")) then
			UIState.StatusColor = Style.Colors.Status.Warning;
		elseif string.find(statusLower, "error") then
			UIState.StatusColor = Style.Colors.Status.Error;
		else
			UIState.StatusColor = Style.Colors.Status.Idle;
		end
	end
	UpdateStatus("initializing");
	local function getPieceData(model)
		local descendants = model:GetDescendants();
		for _, desc in ipairs(descendants) do
			local transparency = desc.Transparency;
			if (desc:IsA("MeshPart") and transparency and (transparency < 0.95)) then
				local wId = getMeshIdNumber(desc.MeshId);
				local wCol = desc.Color;
				if (wId ~= "") then
					for _, entry in ipairs(PIECE_DATABASE) do
						if ((wId == entry.id) and areColorsSimilar(wCol, entry.color)) then
							return entry.char, desc;
						end
					end
				end
			end
		end
		return nil, nil;
	end
	local MAX_DEVIATION = 1.2;
	local BOARD_MARGIN = 2;
	local function worldPosToSunfishIndex(pos)
		local xIndex = math.floor(((pos.X - ORIGIN_X) / TILE_SIZE) + 0.5) + 1;
		local zIndex = math.floor(((pos.Z - ORIGIN_Z) / TILE_SIZE) + 0.5) + 1;
		local file = 9 - xIndex;
		local rank = zIndex;
		if ((file < 0) or (file > 9) or (rank < 0) or (rank > 9)) then
			return nil;
		end
		if ((file < 1) or (file > 8) or (rank < 1) or (rank > 8)) then
			return "UNSTABLE";
		end
		local idealX = ORIGIN_X + ((xIndex - 1) * TILE_SIZE);
		local idealZ = ORIGIN_Z + ((zIndex - 1) * TILE_SIZE);
		local dx = pos.X - idealX;
		local dz = pos.Z - idealZ;
		local distSq = (dx * dx) + (dz * dz);
		if (distSq > (MAX_DEVIATION * MAX_DEVIATION)) then
			return "UNSTABLE";
		end
		return fileRankToIndex(file, rank);
	end
	local BOARD_TILES = nil;
	local BOARD_TILES_KEY = "";
	local function setBoardTiles(tileMap, key)
		BOARD_TILES = tileMap;
		BOARD_TILES_KEY = key or "";
	end
	local function sunfishIndexToWorldPos(index)
		if BOARD_TILES then
			local sq = indexToAlgebraic(index);
			if sq then
				local p = BOARD_TILES[sq];
				if p then
					return Vector3.new(p.x, p.y, p.z);
				end
			end
		end
		return indexToWorldPos(index);
	end
	local BOARD_Y_HINT = 4;
	local function safeGetPartPosition(part)
		local ok, pos = pcall(function()
			return part.Position;
		end);
		if (ok and pos) then
			return pos;
		end
		local ok2, cf = pcall(function()
			return part.CFrame;
		end);
		if (ok2 and cf) then
			return cf.Position;
		end
		return nil;
	end
	local function getBestPieceMesh(model)
		local mabs = math_abs or math.abs;
		local bestPart, bestPos, bestScore = nil, nil, nil;
		local function consider(part)
			if not part then
				return;
			end
			if not part:IsA("BasePart") then
				return;
			end
			local pos = safeGetPartPosition(part);
			if not pos then
				return;
			end
			local xOffset = (pos.X - ORIGIN_X) / TILE_SIZE;
			local zOffset = (pos.Z - ORIGIN_Z) / TILE_SIZE;
			local xFrac = mabs(xOffset - math.floor(xOffset + 0.5));
			local zFrac = mabs(zOffset - math.floor(zOffset + 0.5));
			local score = mabs(pos.Y - BOARD_Y_HINT) + ((xFrac + zFrac) * 0.25);
			local idx = worldPosToSunfishIndex(pos);
			if (type(idx) == "number") then
			elseif (idx == "UNSTABLE") then
				score = score + 10000;
			else
				score = score + 1000000;
			end
			if (not bestScore or (score < bestScore)) then
				bestScore = score;
				bestPart = part;
				bestPos = pos;
			end
		end
		local direct = model:FindFirstChild("Mesh");
		if (direct and direct:IsA("BasePart")) then
			consider(direct);
			if (bestPart and bestPos and (type(worldPosToSunfishIndex(bestPos)) == "number")) then
				return bestPart, bestPos;
			end
		end
		for _, d in ipairs(model:GetDescendants()) do
			if d:IsA("MeshPart") then
				consider(d);
			end
		end
		if not bestPart then
			local pp = model.PrimaryPart;
			if (pp and pp:IsA("BasePart")) then
				consider(pp);
			end
		end
		if not bestPart then
			for _, child in ipairs(model:GetChildren()) do
				if child:IsA("BasePart") then
					consider(child);
					break;
				end
			end
		end
		return bestPart, bestPos;
	end
	local lastEmptyLogTime = 0;
	local lastMissingLogTime = 0;
	local SEARCH_TABLESET_DESCENDANTS = false;
	local SEARCH_PLAYER_DESCENDANTS = false;
	_G.__MatchaChessTablesetState = _G.__MatchaChessTablesetState or {};
	local CT_STATE = _G.__MatchaChessTablesetState;
	local function safeGet(inst, prop)
		local ok, v = pcall(function()
			return inst[prop];
		end);
		if ok then
			return v;
		end
		return nil;
	end
	local function dist2(a, b)
		local dx = a.X - b.X;
		local dy = a.Y - b.Y;
		local dz = a.Z - b.Z;
		return (dx * dx) + (dy * dy) + (dz * dz);
	end
	local Players = game:GetService("Players");
	local function getLocalPlayerName()
		local lp = Players and Players.LocalPlayer;
		return (lp and safeGet(lp, "Name")) or nil;
	end
	local function findWorkspaceModelByName(ws, modelName)
		if (not ws or not modelName) then
			return nil;
		end
		local direct = ws:FindFirstChild(modelName);
		if direct then
			return direct;
		end
		if SEARCH_PLAYER_DESCENDANTS then
			local desc = ws:GetDescendants();
			for i = 1, #desc do
				local inst = desc[i];
				if ((safeGet(inst, "Name") == modelName) and (safeGet(inst, "ClassName") == "Model")) then
					return inst;
				end
			end
		end
		return nil;
	end
	local function getPlayerRootPosition(ws)
		local name = getLocalPlayerName();
		if not name then
			return nil;
		end
		local charModel = findWorkspaceModelByName(ws, name);
		if not charModel then
			return nil;
		end
		local hrp = charModel:FindFirstChild("HumanoidRootPart");
		if not hrp then
			return nil;
		end
		local pos = safeGet(hrp, "Position");
		return pos;
	end
	local function collectChessTablesets(ws)
		local list = {};
		local pool = (SEARCH_TABLESET_DESCENDANTS and ws:GetDescendants()) or ws:GetChildren();
		for i = 1, #pool do
			local inst = pool[i];
			if ((safeGet(inst, "Name") == "ChessTableset") and (safeGet(inst, "ClassName") == "Model")) then
				list[#list + 1] = inst;
			end
		end
		return list;
	end
	local function findFirstPositionDescendant(model)
		local desc = model:GetDescendants();
		for i = 1, #desc do
			local pos = safeGet(desc[i], "Position");
			if pos then
				return pos;
			end
		end
		return nil;
	end
	local function buildBoardTiles(boardModel)
		if not boardModel then
			return nil, 0;
		end
		local tiles = {};
		local count = 0;
		local function tryAdd(inst)
			local nmRaw = safeGet(inst, "Name");
			if (type(nmRaw) ~= "string") then
				return;
			end
			local nm = string.lower(nmRaw);
			if (#nm ~= 2) then
				return;
			end
			local f = string.sub(nm, 1, 1);
			local r = string.sub(nm, 2, 2);
			if ((f < "a") or (f > "h")) then
				return;
			end
			if ((r < "1") or (r > "8")) then
				return;
			end
			local pos = safeGet(inst, "Position");
			if not pos then
				return;
			end
			tiles[nm] = {x=pos.X,y=pos.Y,z=pos.Z};
			count = count + 1;
		end
		local kids = boardModel:GetChildren();
		for i = 1, #kids do
			tryAdd(kids[i]);
		end
		if (count < 64) then
			local desc = boardModel:GetDescendants();
			for i = 1, #desc do
				tryAdd(desc[i]);
			end
		end
		return tiles, count;
	end
	local function positionFromFEN(fen)
		if ((type(fen) ~= "string") or (fen == "")) then
			return nil, 0, nil, "fen_empty";
		end
		local fields = {};
		for token in string.gmatch(fen, "%S+") do
			fields[#fields + 1] = token;
		end
		if (#fields < 4) then
			return nil, 0, nil, "fen_fields";
		end
		local placement = fields[1];
		local active = string.lower(fields[2] or "w");
		local castling = fields[3];
		local epStr = fields[4];
		local board = stringToBoard(INITIAL_BOARD);
		for rank = 1, 8 do
			for file = 1, 8 do
				local idx = fileRankToIndex(file, rank);
				board[idx] = ".";
			end
		end
		local pieceCount = 0;
		local fenRank = 8;
		local file = 1;
		for i = 1, #placement do
			local ch = string.sub(placement, i, i);
			if (ch == "/") then
				fenRank = fenRank - 1;
				file = 1;
			else
				local digit = string.byte(ch);
				if ((digit >= 48) and (digit <= 57)) then
					local n = digit - 48;
					file = file + n;
				else
					if ((fenRank < 1) or (fenRank > 8)) then
						return nil, 0, nil, "fen_rank_range";
					end
					if ((file < 1) or (file > 8)) then
						return nil, 0, nil, "fen_file_range";
					end
					local idx = fileRankToIndex(file, fenRank);
					board[idx] = ch;
					pieceCount = pieceCount + 1;
					file = file + 1;
				end
			end
		end
		local wc = {false,false};
		local bc = {false,false};
		if (castling and (castling ~= "-")) then
			for i = 1, #castling do
				local c = string.sub(castling, i, i);
				if (c == "Q") then
					wc[1] = true;
				end
				if (c == "K") then
					wc[2] = true;
				end
				if (c == "q") then
					bc[1] = true;
				end
				if (c == "k") then
					bc[2] = true;
				end
			end
		end
		local ep = 0;
		if (epStr and (epStr ~= "-")) then
			ep = algebraicToIndex(epStr) or 0;
		end
		local mg_score = 0;
		local eg_score = 0;
		local phase = 0;
		for idx = 0, 119 do
			local p = board[idx];
			if isWhitePiece(p) then
				local mg, eg = getPieceSquareValuesMGEG(p, idx);
				mg_score = mg_score + mg;
				eg_score = eg_score + eg;
				phase = phase + getPiecePhaseWeight(p);
			elseif isBlackPiece(p) then
				local mg, eg = getPieceSquareValuesMGEG(p, idx);
				mg_score = mg_score - mg;
				eg_score = eg_score - eg;
				phase = phase + getPiecePhaseWeight(p);
			end
		end
		local score = math.floor(((mg_score * phase) + (eg_score * (MAX_PHASE - phase))) / MAX_PHASE);
		local pos = Position.new(board, score, wc, bc, ep, 0, nil, mg_score, eg_score, phase);
		if (active == "b") then
			pos = pos:rotate(false);
		end
		return pos, pieceCount, active, nil;
	end
	local function scanBoard()
		local ws = game:GetService("Workspace");
		if not ws then
			return nil, 0;
		end
		local playerPos = getPlayerRootPosition(ws);
		if not playerPos then
			return nil, 0;
		end
		local sets = collectChessTablesets(ws);
		if (#sets == 0) then
			return nil, 0;
		end
		local closestSet = nil;
		local closestD2 = nil;
		local closestAnchor = nil;
		for i = 1, #sets do
			local setModel = sets[i];
			local tableModel = setModel:FindFirstChild("Table");
			if tableModel then
				local anchorPos = findFirstPositionDescendant(tableModel);
				if anchorPos then
					local d2 = dist2(playerPos, anchorPos);
					if (not closestD2 or (d2 < closestD2)) then
						closestD2 = d2;
						closestSet = setModel;
						closestAnchor = anchorPos;
					end
				end
			end
		end
		if (not closestSet or not closestAnchor) then
			return nil, 0;
		end
		local key = string.format("A(%.2f,%.2f,%.2f)", closestAnchor.X, closestAnchor.Y, closestAnchor.Z);
		local fenInst = closestSet:FindFirstChild("FEN");
		if not fenInst then
			return nil, 0;
		end
		local fenStr = safeGet(fenInst, "Value");
		if ((type(fenStr) ~= "string") or (fenStr == "")) then
			return nil, 0;
		end
		local boardModel = closestSet:FindFirstChild("Board");
		if not boardModel then
			return nil, 0;
		end
		local tiles, tileCount = buildBoardTiles(boardModel);
		if (not tiles or (tileCount < 16)) then
			tiles = nil;
		end
		local pos, pieceCount, active, fenErr = positionFromFEN(fenStr);
		if not pos then
			if CONFIG.SHOW_DEBUG then
				warn("[FEN] parse failed: " .. tostring(fenErr) .. " | " .. tostring(fenStr));
			end
			return nil, 0;
		end
		CONFIG.IS_WHITE_TEAM = active == "w";
		if tiles then
			setBoardTiles(tiles, key);
		end
		CT_STATE.closestKey = key;
		CT_STATE.fen = fenStr;
		CT_STATE.isWhiteTurn = active == "w";
		CT_STATE.tileCount = tileCount;
		CT_STATE.tiles = tiles;
		CT_STATE.pieceCount = pieceCount;
		return pos, pieceCount, key, fenStr;
	end
	local function scanBoardStable()
		local pos1, count1, key1, fen1 = scanBoard();
		if ((count1 == 0) or not pos1) then
			return nil, 0;
		end
		wait(CONFIG.STABILITY_DELAY);
		local pos2, count2, key2, fen2 = scanBoard();
		if ((count2 == 0) or not pos2) then
			return nil, 0;
		end
		if ((key1 ~= key2) or (fen1 ~= fen2)) then
			return nil, -1;
		end
		return pos2, count2;
	end
	local function isKingAttacked(board, kingIndex, attackerIsWhite)
		local pawnDir = (attackerIsWhite and S) or N;
		local pawnChar = (attackerIsWhite and "P") or "p";
		for _, side in ipairs({E,W}) do
			local pawnSq = kingIndex + pawnDir + side;
			if (board[pawnSq] == pawnChar) then
				return true;
			end
		end
		local knightChar = (attackerIsWhite and "N") or "n";
		for _, d in ipairs(DIRECTIONS.N) do
			local sq = kingIndex + d;
			if (board[sq] == knightChar) then
				return true;
			end
		end
		local enemyKing = (attackerIsWhite and "K") or "k";
		for _, d in ipairs(DIRECTIONS.K) do
			local sq = kingIndex + d;
			if (board[sq] == enemyKing) then
				return true;
			end
		end
		local rookChar = (attackerIsWhite and "R") or "r";
		local queenChar = (attackerIsWhite and "Q") or "q";
		for _, d in ipairs(DIRECTIONS.R) do
			local sq = kingIndex + d;
			while true do
				local p = board[sq];
				if ((p == " ") or (p == "\n")) then
					break;
				end
				if (p ~= ".") then
					if ((p == rookChar) or (p == queenChar)) then
						return true;
					end
					break;
				end
				sq = sq + d;
			end
		end
		local bishopChar = (attackerIsWhite and "B") or "b";
		for _, d in ipairs(DIRECTIONS.B) do
			local sq = kingIndex + d;
			while true do
				local p = board[sq];
				if ((p == " ") or (p == "\n")) then
					break;
				end
				if (p ~= ".") then
					if ((p == bishopChar) or (p == queenChar)) then
						return true;
					end
					break;
				end
				sq = sq + d;
			end
		end
		return false;
	end
	local function findKing(board, isWhiteKing)
		local kingChar = (isWhiteKing and "K") or "k";
		for i = 0, 119 do
			if (board[i] == kingChar) then
				return i;
			end
		end
		return nil;
	end
	local function isMoveLegal(pos, move)
		local newBoard = cloneBoard(pos.board);
		local p = newBoard[move.i];
		newBoard[move.j] = newBoard[move.i];
		newBoard[move.i] = ".";
		if ((p == "K") and (math.abs(move.j - move.i) == 2)) then
			local kp = math.floor((move.i + move.j) / 2);
			local rookFrom = ((move.j < move.i) and A1) or H1;
			newBoard[rookFrom] = ".";
			newBoard[kp] = "R";
		end
		if ((p == "P") and (move.j == pos.ep)) then
			newBoard[move.j + S] = ".";
		end
		if ((p == "P") and (move.j >= A8) and (move.j <= H8)) then
			newBoard[move.j] = move.prom;
		end
		local kingIndex = findKing(newBoard, true);
		if not kingIndex then
			return false;
		end
		return not isKingAttacked(newBoard, kingIndex, false);
	end
	local function convertMoveForDisplay(move, isWhiteTeam)
		local fromIdx = move.i;
		local toIdx = move.j;
		if not isWhiteTeam then
			fromIdx = 119 - fromIdx;
			toIdx = 119 - toIdx;
		end
		local fromPos = sunfishIndexToWorldPos(fromIdx);
		local toPos = sunfishIndexToWorldPos(toIdx);
		return fromPos, toPos;
	end
	local function updateESP(fromPos, toPos, color)
		if (not fromPos or not toPos) then
			moveLine.Visible = false;
			startCircle.Visible = false;
			endCircle.Visible = false;
			return;
		end
		color = color or Color3.fromRGB(0, 255, 0);
		local fromScreen, fromVisible = WorldToScreen(fromPos);
		local toScreen, toVisible = WorldToScreen(toPos);
		if (fromVisible or toVisible) then
			moveLine.ZIndex = 10;
			moveLine.Color = color;
			moveLine.Transparency = 1;
			moveLine.Thickness = 4;
			moveLine.From = fromScreen;
			moveLine.To = toScreen;
			moveLine.Visible = true;
			startCircle.ZIndex = 10;
			startCircle.Color = color;
			startCircle.Transparency = 1;
			startCircle.Thickness = 3;
			startCircle.Radius = 12;
			startCircle.Filled = false;
			startCircle.Position = fromScreen;
			startCircle.Visible = fromVisible;
			endCircle.ZIndex = 10;
			endCircle.Color = Color3.fromRGB(255, 0, 0);
			endCircle.Transparency = 1;
			endCircle.Radius = 10;
			endCircle.Filled = true;
			endCircle.Position = toScreen;
			endCircle.Visible = toVisible;
		else
			moveLine.Visible = false;
			startCircle.Visible = false;
			endCircle.Visible = false;
		end
	end
	spawn(function()
		while true do
			if currentBestMove then
				local fromPos, toPos = convertMoveForDisplay(currentBestMove, CONFIG.IS_WHITE_TEAM);
				local espColor;
				if searchInProgress then
					espColor = Color3.fromRGB(0, 190, 255);
				else
					espColor = Color3.fromRGB(0, 255, 0);
				end
				updateESP(fromPos, toPos, espColor);
			else
				updateESP(nil, nil);
			end
			wait(CONFIG.ESP_UPDATE_INTERVAL);
		end
	end);
	local globalSearcher = Searcher.new();
	local function startSearchThread(pos, maxDepth, isWhiteTeam)
		if searchInProgress then
			return false;
		end
		searchInProgress = true;
		currentBestMove = nil;
		searchStartTime = tick();
		currentSearchDepth = 0;
		spawn(function()
			local success, err = pcall(function()
				local bookMove, openingName = nil, nil;
				if isWhiteTeam then
					bookMove, openingName = getBookMove(pos, true);
				else
					local unrot = pos:rotate(false);
					bookMove, openingName = getBookMove(unrot, false);
					if bookMove then
						bookMove.i = 119 - bookMove.i;
						bookMove.j = 119 - bookMove.j;
					end
				end
				if (bookMove and isMoveLegal(pos, bookMove)) then
					currentBestMove = bookMove;
					local moveStr = indexToAlgebraic((isWhiteTeam and bookMove.i) or (119 - bookMove.i)) .. "-" .. indexToAlgebraic((isWhiteTeam and bookMove.j) or (119 - bookMove.j));
					local displayText = openingName or moveStr;
					UpdateStatus("BOOK", displayText);
					searchInProgress = false;
					return;
				end
				local searcher = globalSearcher;
				searcher.nodes = 0;
				local bestMove, score = searcher:search(pos, maxDepth, gameHistory);
				local bestMoveFound = nil;
				local bestScoreFound = 0;
				local timeUsed = 0;
				local MAX_TIME = CONFIG.MAX_SEARCH_TIME;
				local previousDepthScore = 0;
				local ttSize = 0;
				for _ in pairs(searcher.tt) do
					ttSize = ttSize + 1;
					if (ttSize > 100000) then
						break;
					end
				end
				if (ttSize > 100000) then
					searcher.tt = {};
					if CONFIG.SHOW_DEBUG then
						print("[TT] Cleared - size exceeded 100k entries");
					end
				end
				searcher.killers = {};
				searcher.nodes = 0;
				for depth = 1, maxDepth do
					currentSearchDepth = depth;
					local dStart = tick();
					if (timeUsed > MAX_TIME) then
						break;
					end
					UpdateStatus("DEPTH " .. depth, "PVS searching...");
					-- ... inside startSearchThread ...
					local alpha, beta;
					local ASPIRATION_WINDOW = 110;
					if ((depth > 2) and (math_abs(previousDepthScore) < (MATE_LOWER - 1000))) then
						-- Tight window for stable positions
						alpha = previousDepthScore - ASPIRATION_WINDOW;
						beta = previousDepthScore + ASPIRATION_WINDOW;
					else
						-- Full window must accommodate MATE_UPPER scores
						alpha = -MATE_UPPER; 
						beta = MATE_UPPER;
					end

					local score = searcher:pvs(pos, alpha, beta, depth, false);

					-- If aspiration fails, re-search with FULL bounds (MATE_UPPER)
					if ((score <= alpha) or (score >= beta)) then
						if CONFIG.SHOW_DEBUG then
							print("[ASPIRATION] Window failed at depth " .. depth .. " (Score: " .. score .. "), re-searching FULL...");
						end
						wait(0.001);
						-- Fix: Use MATE_UPPER here to ensure checkmate scores are valid
						score = searcher:pvs(pos, -MATE_UPPER, MATE_UPPER, depth, false);
					end
					if ((tick() - searchStartTime) > MAX_TIME) then
						if CONFIG.SHOW_DEBUG then
							print("[TIME] Search timeout at depth " .. depth);
						end
						break;
					end
					timeUsed = timeUsed + (tick() - dStart);
					local ttEntry = searcher.tt[pos.hash];
					local m = ttEntry and ttEntry.move;
					if (m and isMoveLegal(pos, m)) then
						if (bestMoveFound and (score < (bestScoreFound - 100))) then
							MAX_TIME = CONFIG.MAX_SEARCH_TIME * 2;
							if CONFIG.SHOW_DEBUG then
								print("[CLUTCH] Score dropped " .. (bestScoreFound - score) .. "cp - extending time!");
							end
						end
						bestMoveFound = m;
						bestScoreFound = score;
						currentBestMove = m;
						previousDepthScore = score;
						UpdateStatus("D" .. depth, indexToAlgebraic(m.i) .. "-" .. indexToAlgebraic(m.j) .. " (" .. score .. ")");
					end
					if (timeUsed > (MAX_TIME * 0.7)) then
						if CONFIG.SHOW_DEBUG then
							print("[TIMEOUT] Stopping before next depth");
						end
						break;
					end
					if (math_abs(bestScoreFound) >= (MATE_LOWER - 2000)) then
						if CONFIG.SHOW_DEBUG then
							print("[MATE] Found at depth " .. depth);
						end
						break;
					end
					wait(0.001);
				end
				if bestMoveFound then
					UpdateStatus("BEST", indexToAlgebraic(bestMoveFound.i) .. "-" .. indexToAlgebraic(bestMoveFound.j));
				else
					UpdateStatus("SEARCHING", "fallback...");
					for _, m in ipairs(pos:genMoves()) do
						if isMoveLegal(pos, m) then
							currentBestMove = m;
							UpdateStatus("LEGAL", "fallback");
							break;
						end
					end
				end
			end);
			searchInProgress = false;
			if not success then
				warn("[Search Crash]: " .. tostring(err));
				UpdateStatus("CRASHED", "retrying...");
			end
		end);
		return true;
	end
	local GAME_HISTORY = {};
	local lastBoardHash = "";
	local maxPiecesSeen = 0;
	local consecutiveStableScans = 0;
	local REQUIRED_STABLE_SCANS = 2;
	local lastRawCount = 0;
	local stableLowCountFrames = 0;
	local CAPTURE_CONFIRM_FRAMES = 15;
	spawn(function()
		local debounce = false;
		local refreshDebounce = false;
		while true do
			local success, err = pcall(function()
				local currentMousePos = getSafeMousePosition();
				local bounds = UserInterface.GetButtonBounds();
				if ismouse1pressed() then
					if not UserInterface.Drag.IsDragging then
						local inHeaderX = (currentMousePos.X >= bounds.Header.X1) and (currentMousePos.X <= bounds.Header.X2);
						local inHeaderY = (currentMousePos.Y >= bounds.Header.Y1) and (currentMousePos.Y <= bounds.Header.Y2);
						local inRefreshButton = (currentMousePos.X >= bounds.Refresh.X1) and (currentMousePos.X <= bounds.Refresh.X2) and (currentMousePos.Y >= bounds.Refresh.Y1) and (currentMousePos.Y <= bounds.Refresh.Y2);
						if (inHeaderX and inHeaderY and not inRefreshButton) then
							UserInterface.Drag.IsDragging = true;
							UserInterface.Drag.StartMousePos = currentMousePos;
							UserInterface.Drag.StartWindowPos = UserInterface.Position;
						end
					else
						local delta = Vector2.new(currentMousePos.X - UserInterface.Drag.StartMousePos.X, currentMousePos.Y - UserInterface.Drag.StartMousePos.Y);
						UserInterface.Position = Vector2.new(UserInterface.Drag.StartWindowPos.X + delta.X, UserInterface.Drag.StartWindowPos.Y + delta.Y);
					end
				else
					UserInterface.Drag.IsDragging = false;
				end
				local refreshHovered = (currentMousePos.X >= bounds.Refresh.X1) and (currentMousePos.X <= bounds.Refresh.X2) and (currentMousePos.Y >= bounds.Refresh.Y1) and (currentMousePos.Y <= bounds.Refresh.Y2);
				UserInterface.Buttons.Side.Hovered = false;
				UserInterface.Buttons.Refresh.Hovered = refreshHovered;
				if (ismouse1pressed() and not UserInterface.Drag.IsDragging) then
					if (refreshHovered and not refreshDebounce) then
						refreshDebounce = true;
						UpdateStatus("refreshing", "please wait...");
						searchInProgress = false;
						lastBoardHash = "";
						maxPiecesSeen = 0;
						consecutiveStableScans = 0;
						stableLowCountFrames = 0;
						lastRawCount = 0;
						currentBestMove = nil;
						updateESP(nil, nil);
						scrapeAssets();
						GAME_HISTORY = {};
						wait(0.3);
						UpdateStatus("refresh complete", "scanning...");
						wait(0.2);
					end
					debounce = false;
					refreshDebounce = false;
				end
				local sliderStartY = UserInterface.Position.Y + 28 + 36;
				local sliderBarX = UserInterface.Position.X + 55;
				local sliderBarWidth = 100;
				local timeSliderY = sliderStartY + 22;
				local depthSlider = UserInterface.Sliders.Depth;
				local timeSlider = UserInterface.Sliders.Time;
				local inDepthSlider = (currentMousePos.X >= (sliderBarX - 5)) and (currentMousePos.X <= (sliderBarX + sliderBarWidth + 5)) and (currentMousePos.Y >= (sliderStartY - 5)) and (currentMousePos.Y <= (sliderStartY + 15));
				local inTimeSlider = (currentMousePos.X >= (sliderBarX - 5)) and (currentMousePos.X <= (sliderBarX + sliderBarWidth + 5)) and (currentMousePos.Y >= (timeSliderY - 5)) and (currentMousePos.Y <= (timeSliderY + 15));
				if (ismouse1pressed() and not UserInterface.Drag.IsDragging) then
					if inDepthSlider then
						depthSlider.isDragging = true;
					elseif inTimeSlider then
						timeSlider.isDragging = true;
					end
				else
					depthSlider.isDragging = false;
					timeSlider.isDragging = false;
				end
				if depthSlider.isDragging then
					local percent = (currentMousePos.X - sliderBarX) / sliderBarWidth;
					percent = math.max(0, math.min(1, percent));
					local exactVal = depthSlider.min + ((depthSlider.max - depthSlider.min) * percent);
					depthSlider.value = math.floor(exactVal + 0.5);
					CONFIG.SEARCH_DEPTH = depthSlider.value;
				end
				if timeSlider.isDragging then
					local percent = (currentMousePos.X - sliderBarX) / sliderBarWidth;
					percent = math.max(0, math.min(1, percent));
					local exactVal = timeSlider.min + ((timeSlider.max - timeSlider.min) * percent);
					timeSlider.value = math.floor((exactVal * 10) + 0.5) / 10;
					CONFIG.MAX_SEARCH_TIME = timeSlider.value;
				end
				UserInterface.Update();
			end);
			wait(0.001);
		end
	end);
	print("[Phase 5] Starting optimized solver with Capture Support & UI...");
	UpdateStatus("Ready");
	while true do
		local success, err = pcall(function()
			local pos, pieceCount = scanBoardStable();
			if (pieceCount == -1) then
				UpdateStatus("MOVING", "waiting...");
				consecutiveStableScans = 0;
				return;
			end
			if not pos then
				if (pieceCount == 0) then
					UpdateStatus("WAITING", "no board");
					consecutiveStableScans = 0;
				end
				return;
			end
			if (pieceCount > maxPiecesSeen) then
				maxPiecesSeen = pieceCount;
				stableLowCountFrames = 0;
			elseif (pieceCount < maxPiecesSeen) then
				if (pieceCount == lastRawCount) then
					stableLowCountFrames = stableLowCountFrames + 1;
				else
					stableLowCountFrames = 0;
				end
				lastRawCount = pieceCount;
				if (stableLowCountFrames > CAPTURE_CONFIRM_FRAMES) then
					maxPiecesSeen = pieceCount;
				else
					UpdateStatus("VERIFY", stableLowCountFrames .. "/" .. CAPTURE_CONFIRM_FRAMES);
					consecutiveStableScans = 0;
					return;
				end
			else
				stableLowCountFrames = 0;
				lastRawCount = pieceCount;
			end
			local currentHash = getBoardHash(pos.board);
			if (currentHash ~= lastBoardHash) then
				GAME_HISTORY[pos.hash] = (GAME_HISTORY[pos.hash] or 0) + 1;
			end
			if (currentHash == lastBoardHash) then
				return;
			end
			consecutiveStableScans = consecutiveStableScans + 1;
			if (consecutiveStableScans < REQUIRED_STABLE_SCANS) then
				UpdateStatus("STABLE", consecutiveStableScans .. "/" .. REQUIRED_STABLE_SCANS);
				return;
			end
			UpdateStatus("Solving...");
			local started = startSearchThread(pos, CONFIG.SEARCH_DEPTH, CONFIG.IS_WHITE_TEAM, GAME_HISTORY);
			if started then
				lastBoardHash = currentHash;
				consecutiveStableScans = 0;
			else
				UpdateStatus("BUSY", "queuing...");
			end
		end);
		if not success then
			UpdateStatus("Error: " .. tostring(err));
			if CONFIG.SHOW_DEBUG then
				warn("[Scanner Error] " .. tostring(err));
			end
		end
		wait(CONFIG.SCAN_INTERVAL);
	end
	print("[Phase 5] Threaded solver with progressive updates complete.");
end);
